# 아이템 87. 커스텀 직렬화 형태를 고려해보라

### Serializable를 구현하면 현재 구현에 발이 묶여 다음 릴리즈 때 버릴 수 없다. 그러니 Serializable은 고민 후에 사용하라

직렬화란 무엇인가
객체를 바이트 스트림으로 인코딩
* 역직렬화 : 바이트 스트림을 객체로 인코딩

### 직렬화를 사용할 때 고려해야 하는 점
* 유연성, 성능, 정확성
* 기본 직렬화 형태와 거의 같은 결과가 나오는가
* 기본 직렬화 형태가 객체의 물리적 모습을 인코딩하는가
* **물리적인 모습과 논리적인 모습이 같은가**

### 객체의 물리적 표현과 논리적 내용이 같다면 기본 직렬화 형태라도 무방하다
```java
public class Name implements Serializable {
    
    /**
     * 성. null이 아니어야함
     * @serial
     */
    private final String lastName;
    
    /**
     * 이름. null이 아니어야 함.
     * @serial
     */
    private final String firstName;
    
    /**
     * 중간이름. 중간이름이 없다면 null.
     * @serial
     */
    private final String middleName;
}
```
* 직렬화는 불변식을 보장하고, 보안을 위해 readObject 메서드를 제공해야할 때가 많다.
* 위 Name 3개 필드는 private이지만, 공개 API에 속한다.

### 기본 직렬화 형태에 적합하지 않은 클래스
```java
public final class StringList implements Serializable {
    private int size = 0;
    private Entry head = null;
    
    private static class Entry implements Serializable {
        String data;
        Entry next;
        Entry previous;
    }
}
```
Entry에 데이터가 담겨있고, 양방향 연결을 하는 Entry가 담겨 있다. 
-> Entry에 데이터와 다른 Entry가 또 2개 존재하는 형태

논리적으로 생각하는것 : A-B-C
물리적으로 존재하는 구조 : A(B)-(A)B(c)-(B)C

### 객체의 물리적 표현과 논리적 표현의 차이가 클 때 기본 직렬화 형태를 사용하는 경우 생기는 문제
#### 공개 API가 현재의 내부 표현 방식에 영구히 묶인다.
* 앞의 예에서 private 클래스인 StringList.Entry가 공개 API가 되어버린다.
* 다음 릴리스에서 내부 표현 방식을 바꾸더라도 StringList 클래스는 여전히 연결 리스트로 표현된 입력도 처리할 수 있어야 한다.
* 즉 연결 리스트를 더 이상 사용하지 않더라도 관련 코드를 제거할 수 없다.
#### 너무 많은 공간을 차지할 수 있다.
#### 시간이 너무 많이 걸릴 수 있다.
* 직렬화 로직은 객체 그래프의 위상에 관한 정보가 없으니 그래프를 직접 순회해볼 수밖에 없다.
#### 스택 오버플로를 일으킬 수 있다.
* 기본 직렬화 절차는 재귀적인 객체 그래프 순회를 하는데, 객체 크기가 과도하게 크지 않더라도 스택오버플로우가 날 수 있다.


### 합리적인 커스텀 직렬화 형태를 갖춘 StringList
```java
public final class StringList implements Serializable {
    private transient int size = 0;
    private transient Entry head = null;
    
    // 이제는 직렬화되지 않는다.
    private static class Entry {
        String data;
        Entry next;
        Entry previous;
    }
    
    // 지정한 문자열을 이 리스트에 추가한다.
    public final void add(String s) {...}
    
    /**
     * 이 {@code StringList} 인스턴스를 직렬화한다.
     * 
     * @serialData 이 리스트의 크기(포함된 문자열의 개수)를 기록한 후
     * ({@code int}), 이어서 모든 원소를(각각은 {@code String})
     * 순서대로 기록한다.
     */
    private void writeObject(ObjectOutputStream s) throws IOException {
     	//기본 직렬화를 수행한다. (객체 -> byte)
        s.defaultWriteObject();
        s.writeInt(size);
        
        // 커스텀 역직렬화를 수행한다.
        // 모든 원소를 올바른 순서로 기록한다.
        for (Entry e = head; e != null; e = e.next)
            s.writeObject(e.data);
    }
    
    private void readObject(ObjectInputStream s) throws IOException, ClassNotFoundException {
        //기본 역직렬화를 수행한다.
        s.defaultReadObject();
        int numElements = s.readInt();
        
        // 커스텀 역직렬화 부분
        // 모든 원소를 읽어 이 리스트에 삽입한다.
        for(int i = 0; i < numElements; i++) {
            add((String) s.readObject());
        }
    }
}
```
* writeObject가 맨 처음으로 dafaultWiteObject를 호출하고있다.
* readObject 가 맨 처음으로 defaultReadObject를 호출하고 있다.
* 모든 필드가 transient여도, defaultWriteObject를 통해 직렬화 형식으로 바뀐다.
* 객체의 논리적 상태를 구성하는 값이라는 확신이 있을 때만 non-transient필드로 만들어라(대부분 필드는 transient 필드여야 한다.)

### 참고 사항
어떤 직렬화 형식 이용하건, 직렬화 가능 클래스 구현할 때 serial version UID 를 명시적으로 선언해야 한다. (Item 74)
