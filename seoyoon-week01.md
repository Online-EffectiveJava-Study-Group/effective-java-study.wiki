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




#### 인터페이스는 믹스인(mixin) 정의에 안성맞춤이다.

**믹스인이란 클래스가 구현할 수 있는 타입으로, 믹스인을 구현한 클래스에 원래의 '주된 타입' 외에도 특정 선택적 행위를 제공한다고 선언하는 효과를 준다.**

대상 타입의 주된 기능에 선택적 기능을 '혼합(mixed in)'한다고 해서 믹스인이라 부른다.

추상 클래스로는 믹스인을 정의할 수 없다. 이유는 기존 클래스에 덧씌울 수 없기 때문이다. 클래스는 두 부모를 상속받을 수 없고, 클래스 계층구조에는 믹스인을 삽입하기에 합리적인 위치가 없기 때문이다.


#### **인터페이스로는 계층구조가 없는 타입 프레임워크를 만들 수 있다.** 

타입을 계층적으로 정의하면 수많은 개념을 구조적으로 잘 표현할 수 있지만, 현실에서는 계층을 엄격히 구분하기 어려운 개념도 있다.
아래 코드처럼 타입을 인터페이스로 정의하면 가수 클래스가 Singer와 Songwriter 모두를 구현해도 전혀 문제되지 않는다.
Singer와 Songwriter 모두를 확장하고 새로운 메서드까지 추가한 제 3의 인터페이스를 정의할 수도 있다.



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



#### 디폴트 메서드

인터페이스의 메서드 중 구현 방법이 명백한 것이 있다면, 그 구현을 디폴트 메서드로 제공해줄 수 있다. 이는 프로그래머의 일을 상당히 덜어준다.




#### 디폴트 메서드의 제약

많은 인터페이스가 equals와 hashCode 같은 Object의 메서드를 정의하고 있지만, 이들은 디폴트 메서드로 제공해서는 안 된다.

또한 인터페이스는 인스턴스 필드를 가질 수 없고 public이 아닌 정적 멤버도 가질 수 없다(단, private 정적 메서드는 예외다).



## 골격 구현 클래스(skeletal implementation)

인터페이스와 추상 골격구현 클래스를 함께 제공하는 방식으로 인터페이스와 추상 클래스의 장점을 모두 사용하는 방법도 있다. 인터페이스로는 타입을 정의하고, 디폴드 메서드도 제공할 수 있다. 거기에 골격 구현 클래스는 나머지 메서드들까지 구현한다. 이를 **템플릿 메서드 패턴**이라 한다.

이 내용을 예제로 보면

자판기 인터페이스가 있고, 그것을 구현하는 음료수 자판기, 커피 자판기가 있다.



```
public interface Vending {
    void start();
    void chooseProduct();
    void stop();
    void process();
}


public class BaverageVending implements Vending {
    @Override
    public void start() {
        System.out.println("vending start");
    }

    @Override
    public void chooseProduct() {
        System.out.println("choose menu");
        System.out.println("coke");
        System.out.println("energy drink");
    }

    @Override
    public void stop() {
        System.out.println("stop vending");
    }

    @Override
    public void process() {
        start();
        chooseProduct();
        stop();
    }
}

public class CoffeeVending implements Vending {
    @Override
    public void start() {
        System.out.println("vending start");
    }

    @Override
    public void chooseProduct() {
        System.out.println("choose menu");
        System.out.println("americano");
        System.out.println("cafe latte");
    }

    @Override
    public void stop() {
        System.out.println("stop vending");
    }

    @Override
    public void process() {
        start();
        chooseProduct();
        stop();
    }
}

```

두 구현체 모두 Vending 인터페이스를 구현한다. 그런에 상품을 선택하는 chooseProduct 메소드를 제외하고 전부 다 같은 동작을 한다. 중복 코드를 제거하기 위해  추상 골격 구현을 이용해 중복 코드를 제거 해보자.



```
public abstract class AbstractVending implements Vending {
    @Override
    public void start() {
        System.out.println("vending start");
    }

    @Override
    public void stop() {
        System.out.println("stop vending");
    }

    @Override
    public void process() {
        start();
        chooseProduct();
        stop();
    }
}
```



```
public class BaverageVending extends AbstractVending implements Vending {
    @Override
    public void chooseProduct() {
        System.out.println("choose menu");
        System.out.println("coke");
        System.out.println("energy drink");
    }
}

public class CoffeeVending extends AbstractVending implements Vending {
    @Override
    public void chooseProduct() {
        System.out.println("choose menu");
        System.out.println("americano");
        System.out.println("cafe latte");
    }
}
```



위와 같은 간단한 예제로 인터페이스의 디폴트 메소드를 사용하지 않고 추상 골격 구현 클래스를 만들어 중복을 제거할 수 있다. 





#### 핵심 정리

다중 구현용 타입으로는 인터페이스가 가장 적당하다.
복잡한 인터페이스라면 구현하는 수고를 덜어주는 골격 구현을 함께 제공해보자.
골격 구현은 '가능한 한' 인터페이스의 디폴트 메서드로 제공하여 인터페이스를 구현한 모든 곳에서 활용하도록 하자.





