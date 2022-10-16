# 아이템3. private 생성자나 열거 타입으로 싱글턴임을 보증하라

## 싱글턴
- 인스턴스를 오직 하나만 생성할 수 있는 클래스로 생성자를 private으로 선언
## 사용이유
- 한번의 객체 생성으로 재 사용이 가능하기 때문에 메모리 낭비를 방지할 수 있다.
- 싱글톤으로 생성된 객체는 무조건 한번 생성으로 전역성을 띄기에 다른 객체와 공유가 용이하다.

## 싱글턴을 만드는 방식
### 1. public static final 변수에 인스턴스 초기화

```java
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() {}

    public void leaveTheBuilding() {

    }
}
```
- 생성자는 Elvis클래스의 INSTANCE 필드를 초기화할 때 단 한 번만 호출
- 클라이언트 쪽에서 접근할 수 있는 생성자가 없으므로, 해당 인스턴스가 전체 시스템에서 단 하나임이 보증
```java
Elvis elvis1 = Elvis.INSTANCE;
Elvis elvis2 = Elvis.INSTANCE;
```

 #### 장점
- 해당 클래스가 싱글턴임이 api에서 명백히 드러남. (public static 필드가 final이므로 해당 필드가 절대로 다른 객체를 참조할 수 없음)
- 코드가 간결함.

 #### 점검사항
- 한 가지 예외는 권한이 있는 클라이언트가 리플렉션 api를 사용하여 private 생성자를 호출하는 경우가 있음.
- 이와 같은 공격을 방지하기 위해 생성자를 수정하여 두 번째 객체가 생성되려 할 때 예외를 던지게 하면 됨.
```java
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() {
        if(INSTANCE! = null){
            throw new IllegalStateException("this object should be singleton");
        }
    }

    public void leaveTheBuilding() {

    }
}
```

### 2. 정적 펙토리 메서드를 public static 멤버로 제공
```java
public class Elvis {
    private static final Elvis INSTANCE = new Elvis();
    private Elvis() {}
    
    public static Elvis getInstance() {
        return INSTANCE;
    }
}
```
- 인스턴스를 미리 생성해두고 정적 팩터리 메서드를 사용하여 인스턴스를 제공하는 방식.
- getInstance() 메서드를 통해 항상 같은 객체를 반환.

장점
- 정적 팩터리 메서드를 사용하기 때문에 원한다면 싱글턴 방식이 아니게 변경할 수 있음.
```java
public static Elvis getInstance() {
    return new Elvis();
}
```
- 정적 팩터리를 제네릭 싱글턴 팩터리로 만들 수 있음.
```java
 private static applySame<Object> IDENTITY = new applySame<Object>() { ... };
 public static <T> applySame<T> identityFunction() {
	return (applySame<T>) IDENTITY;
 }
```
- 정적 팩터리의 메서드 참조를 Supplier로 사용할 수 있음.
```java
public class Main {
    public static void main(String[] args) {
        Supplier<Elvis> supplier = Elvis::getInstance;
        Elvis elvis = supplier.get();

        Elvis elvis1 = Elvis.getInstance();
        System.out.println("supplier 이용 elvis : "+elvis);
        System.out.println("static 함수 이용 : "+elvis1);
    }
}
```
- 이러한 장점들이 필요하지 않다면 public 필드 방식이 좋다.

#### 두 방식의 단점
- 두 가지 방식의 단점은 singleton 클래스를 직렬화하려면 단순히 Serializalbe를 구현한다고 선언하는 것만으로는 부족하다.
-> 모든 인스턴스 필드를 transient라고 선언하고 readResolve 메서드를 제공해야 한다.
-> 이렇게 하지 않으면 직렬화된 인스턴스를 역직렬화할 때 새로운 인스턴스가 만들어진다.
- 즉 위의 코드에서 가짜 Elvis가 만들어진다는 의미이다.

### 3. 원소가 하나인 열거 타입을 선언
```java
public enum Elvis {
    INSTANCE;

    public void leaveTheBuilding() {
        System.out.println("Elvis leave the building");
    }
}
```
```
public class Main {
    public static void main(String[] args) {
        Elvis elvis = Elvis.INSTANCE;
        elvis.leaveTheBuilding();
    }
}
```
#### enum의 특성
1. 상수들만 모아놓은 클래스로 생성자, 메서드를 가질 수 있다.
2. private한 생성자를 가진다.
3. enum타입은 고정된 상수들의 집합으로써, 다른 패키지나 클래스에서 enum 타입에 접근해서 동적으로 어떤 값을 정해줄 수 없다.

#### 장점
- public 필드 방식과 비슷하지만, 더 간결하고 추가 노력 없이 직렬화할 수 있다.
- 복잡한 직렬화 상황이나 리플렉션 공격에서도 제2의 인스턴스가 생기는 일을 막아준다.
- 대부분 상황에서는 원소가 하나뿐인 열거 타입이 싱글턴을 만드는 가장 좋은 방법이다.
- 단 만들려는 싱글턴이 Enum 외의 클래스를 상속해야 한다면 이 방법은 사용할 수 없다.


## Reflection API란?

- 구체적인 클래스 타입을 알지 못해도 그 클래스의 정보(메서드, 타입, 변수 등등)에 접근할 수 있게 해주는 자바 API
- 힙 영역에 로드된 Class 타입의 객체를 통해 클래스의 인스턴스를 생성할 수 있게 지원하고, 인스턴스의 필드와 메서드를 접근 제어자와 상관없이 사용할 수 있도록 지원

 #### cf) JVM 구조
- JVM의 클래스 로더에서  클래스 정보(클래스 명, 메서드, 변수 등) 를 메모리의 메서드 영역에 로드(클래스 로딩)하고 , 로딩이 완료된 클래스에 대하여 Class 객체를 생성 후 메모리의 힙 영역에 저장
![image](https://user-images.githubusercontent.com/30307032/196029830-3443ce5f-c7e8-45a7-839c-9c35aac05760.png)


#### EX) Reflection API

```java
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    private String name = "Elvis";
    private int age = 25;

    private Elvis() {}

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    private void setAge(int age) {
        this.age = age;
    }

    private void setName(String name) {
        this.name = name;
    }
}

```

- private한 생성자를 호출하여 신규 인스턴스 생성
```java
import java.lang.reflect.Constructor;
import java.lang.reflect.InvocationTargetException;

public class Main {
    public static void main(String[] args) throws NoSuchMethodException, InvocationTargetException, InstantiationException, IllegalAccessException {
        Elvis elvis = Elvis.INSTANCE;

        //Class객체에 있는 Elvis 클래스 정보를 받아옴
        Class<? extends Elvis> elvisClass = elvis.getClass();
        //Elvis 클래스 내 선언된 생성자 정보를 가져옴
        Constructor<? extends Elvis> constructor = elvisClass.getDeclaredConstructor();
        
        constructor.setAccessible(true); //private 생성자를 호출할 수 있도록 설정
        Elvis elvis2 = constructor.newInstance(); //newInstance 메서드를 통해 객체 생성

        System.out.println(elvis2.getAge());
    }
}
```

- private 필드 호출
```java
public class Main2 {
    public static void main(String[] args) throws NoSuchFieldException, IllegalAccessException {
        Elvis elvis = Elvis.INSTANCE;
        Class<? extends Elvis> elvisClass = elvis.getClass();

        // 1. private 필드에 접근하여 값 변경
        Field elvisName = elvisClass.getDeclaredField("name");

        elvisName.setAccessible(true);

        System.out.println(elvisName.get(elvis)); //출력값 : elvis

        elvisName.set(elvis, "DAEHYUK");
        System.out.println(elvis.getName()); //출력값 : DAEHYUK

        // 2. private 메소드 실행
          
    }
}
```

- private method 호출
```java
public class Main2 {
    public static void main(String[] args) throws NoSuchMethodException, InvocationTargetException, IllegalAccessException {
        Elvis elvis = Elvis.INSTANCE;
        Class<? extends Elvis> elvisClass = elvis.getClass();

        Method setElvisAge = elvisClass.getDeclaredMethod("setAge", int.class);

        setElvisAge.setAccessible(true);
        setElvisAge.invoke(elvis, 30);

        System.out.println(elvis.getAge());
    }
}

```
  Reflection API를 활용하여, 클래스 이름만 알고 있다면 언제든 메모리를 참조하여 정보를 가져올 수 있음.
