# Item20. 추상클래스보다는 인터페이스를 우선하라



자바에서 사용할 수 있는 다중 구현 메커니즘은 '추상클래스', '인터페이스' 두가지이다. 자바 8부터는 인터페이스에서도 디폴트메소드를 제공할 수 있게 되어 두 메커니즘 모두 인스턴스 메서드를 구현 형태로 제공할 수 있다. 



```
public interface Hello {
    default void say() {
        System.out.println("Hello World");
    }
}
```





## 추상클래스와 인터페이스의 차이



사용하는 형태는 비슷하지만 가장 큰 차이는 추상 클래스가 정의한 타입을 구현하는클래스는 추상 클래스의 하위 클래스가 된다는 점이다. 또한 자바에서는 단일 상속만 지원하고있어 추상 클래스 방식은 새로운 타입을 정의하는데 제약이 있다.

반면 인터페이스는 다중 선언이 가능하고 기존에 사용하는 클래스에서도 클래스 선언에 implements구문 추가로 보다 쉽게 새로운 인터페이스 구현이 가능하다.


![images_gillog_post_86e393f3-7238-4959-a080-6e8b2b1710a0_image](https://user-images.githubusercontent.com/97775836/192142277-3b38207a-7c6f-491d-b7cd-ffbb60ee05fa.png)



그림에서처럼 abstrct방식은 동일한 형태의 class들을 묶어 처리가 가능하도록 한다. 이때 Animal에서 Mokey, Kim, Gil에서 공통적으로 사용하는 메서드를 묶어 정의해둔다면 보다 편리하게 사용이 가능하다.

반면 interface방식을 사용하면 상속관계와 상관없이 공통된 메서드를 사용해 공통적인 기능을 작성할 수 있다. 














## 인터페이스의 장점



 책에서 설명하는 인터페이스의 장점




#### **기존 클래스에도 손쉽게 새로운 인터페이스를 구현할 수 있다.** 

클래스 선언에 `implements` 구문만 추가하면 된다. 반면 새로운 추상 클래스를 기존 클래스에 추가하는 것은 어렵다. 두 클래스가 같은 추상 클래스를 확장하기 원하는 경우, 그 추상 클래스는 계층 구조상 두 클래스의 공통 조상이어야하며, 새로 추가된 추상 클래스의 모든 자손이 이를 상속하게 되는 것이다.



#### **인터페이스로는 계층구조가 없는 타입 프레임워크를 만들 수 있다.** 

타입을 계층적으로 정의하면 수많은 개념을 구조적으로 잘 표현할 수 있지만, 현실에서는 계층을 엄격히 구분하기 어려운 개념도 있다.



```
public interface Singer{

    AudioClip sing(Song s);

}



public interface SongWriter{

    Song compose(int chartPosition);

}



public interface SingerSongWriter extends Singer, SongWriter{

    AudioClip strum();

    void actSensitive();

}
```



#### **골격 구현 클래스는 추상 클래스처럼 구현을 도와주는 동시에 추상 클래스로 타입을 정의할 때 따라오는 제약에서 자유롭다**.

 반드시 이렇게 구현해야하는 것은 아니며, 구조상 골격 구현을 확장하지 못한다면 인터페이스를 직접 구현하면 된다. 이러한 경우에도 인터페이스가 직접 제공하는 디폴트 메서드를 여전히 누릴 수 있으며, 골격 구현 클래스를 우회적으로 이용할 수 있다. 인터페이스를 구현한 클래스에서 해당 골격 구현을 확장한 private 내부 클래스를 정의하고, 각 메서드 호출을 내부 클래스의 인스턴스에 전달하는 것이다. 이 방식을 simulated muliple inheritance라 하며, 다중 상속의 많은 장점을 제공하면서 동시에 단점은 피하게 해준다.



골격 구현 작성은 다음 순서를 따르면 된다.

1. ###### 다른 메서드들의 구현에 기반 메서드 선정

2. ###### 기반 메서드들을 사용해 직접 구현할 수 있는 메서드를 모두 디폴트 메서드로 제공

3. ###### 단, equals(), hashCode()는 제공하면 안된다.

4. ###### 기반 메서드나 디폴트 메서드로 만들지 못한 메서드가 남아 있다면, 인터페이스를 구현하는 골격 구현 클래스를 만들어 남은 메서드를 작성

5. ###### 골격 구현은 기본적으로 상속이므로, 설계 및 문서화 지침을 따라야 한다.


##### 골격 구현 클래스 예제

```
// Map.Entry 인터페이스나 그 하위 인터페이스로는 이 골격 구현 제공 불가능
// equals, hashCode, toString 재정의 할 수 없기 때문
public abstract class AbstractMapEntry<K,V> implements Map.Entry<K,V>{

    // 변경 가능한 엔트리는 이 메서드를 반드시 재정의
    @Override public V setValue(V value){
        throw new UnsupportedOperationException();
    }

    // Map.Entry.equals의 일반 규약 구현
    @Override public boolean equals(Object o){
        if(o == this) return true;
        if(!(o instanceof Map.Entry)) return false;
        Map.Entry<?,?> e = (Map.Entry) o;
        return Objects.equals(e.getKey(), getKey())
                && Objects.equals(e.getValue(), getValue());
    }

    // Map.Entry.hashCode 일반 규약 구현
    @Override public int hashCode() {
        return Objects.hashCode(getKey()) ^ Objects.hashCode(getValue());
    }

    @Override public String toString(){
        return getKey() + "=" +getValue();
    }

}
```








