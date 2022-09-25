# 아이템1 . 생성자 대신 정적 팩터리 메서드를 고려하라

인스턴스를 생성하는 기본적인 방법은 public 생성자를 사용하는 방법이지만, 해당 클래스의 인스턴스를 리턴하는 정적 팩터리 메서드(객체 생성의 역할을 하는 클래스 메서드)를 사용하는 방법도 있다.


## 정적 팩토리 메서드의 장점
### 1. 객체 특성에 대한 정확한 명칭 사용 가능
- 생성자와 매개변수 만으로는 해당 객체가 어떤 기능을 하는지 정확히 파악하기 어려울 수 있음.
- 정적 팩터리 메서드 명을 잘 지으면 반환될 객체의 특성을 쉽게 파악가능
```java
public class LottoFactory() {
  private static final int LOTTO_SIZE = 6;

  private static List<LottoNumber> allLottoNumbers = ...; // 1~45까지의 로또 넘버

  public static Lotto createAutoLotto() {
    Collections.shuffle(allLottoNumbers);
    return new Lotto(allLottoNumbers.stream()
            .limit(LOTTO_SIZE)
            .collect(Collectors.toList()));
  }

  public static Lotto createManualLotto(List<LottoNumber> lottoNumbers) {
    return new Lotto(lottoNumbers);
  }

}
```

### 2. 호출될 때마다 인스턴스를 새로 생성하지 않아도 됨.
인스턴스를 미리 만들어 놓거나 새로 생성한 인스턴스를 캐싱하여 재활용하는 식으로 불필요한 객체 생성을 피할 수 있음.

ex) 싱글톤 패턴
```java
public class CompanyInfo {
    private static CompanyInfo instance;

    private String companyName;
    private String companyAddr;

    private CompanyInfo() {};

    public static CompanyInfo getInstance() {
        if (instance == null) {
            synchronized (CompanyInfo.class) {
                instance = new CompanyInfo();
            }
        }
        return instance;
    }
    ···
}
```

싱글톤이란?
생성자가 여러 차례 호출되어도 실제로 생성되는 객체의 인스턴스는 하나이며, 최초 생성 이후에 호출된 생성자는 최초에 생성한 객체를 리턴하는 패턴
(자바에서는 생성자를 private로 선언해서 생성 불가하게 하고, getinstance() 메서드로 받아서 사용)

싱글톤을 사용하는 이유 
1. 필요할 때마다 인스턴스를 생성하게 되면 계속해서 생성된 클래스들이 메모리를 차지하기 때문에 낭비가 될 수 있음.
   싱글톤으로 딱 한번 클래스를 생성하여 재활용을 하게 되면 고정된 메모리 영역을 사용하기 때문에 메모리낭비 방지
2. 인스턴스가 전역으로 사용되기 때문에 다른 클래스간 데이터 공유가 쉬움.
-> 멀티쓰레드 환경의 경우 동시에 접근하면 문제가 될 수 있기 때문에 getInstance 호출 시 synchronized 혹은 LazyHolder 방식을 사용.

 1) synchonized 방식 (현재 권장하지 않는 방식)
  - 모든 쓰레드에 대하여 class를 동기화
   Thread A와 Thread B가 있다고 하자. Thread A가 instance의 생성을 완료하기 전에 메모리 공간에 할당이 가능하기 때문에,
   Thread B가 할당된 것을 보고 instance를 사용하려고 하나 생성과정이 모두 끝난 상태가 아니기 때문에 오동작할 수 있음.

 2) LazyHolder 방식
  - 객체가 필요할 때로 초기화를 미루는 방식
```java
public class Singleton {
  private Singleton() {}
  public static Singleton getInstance() {
    return LazyHolder.INSTANCE;
  }
  
  private static class LazyHolder {
    private static final Singleton INSTANCE = new Singleton();  
  }
}
```

Singleton 클래스에는 LazyHolder 클래스의 변수가 없기 때문에 Singleton 클래스 로딩 시 LazyHolder 클래스를 초기화하지 않는다.
LazyHolder 클래스는 Singleton 클래스의 getInstance() 메서드에서 LazyHolder.INSTANCE를 참조하는 순간 Class가 로딩되며 초기화가 진행된다.
Class를 로딩하고 초기화하는 시점은 thread-safe를 보장하기 때문에 thread-safe 하면서 성능도 보장

### 3. 반환하고자 하는 타입의 하위 타입이기만 하면 어떤 타입을 반환하던 상관없음.
생성자를 사용하면 생성되는 객체의 클래스가 하나로 고정되나,
정적 팩토리 메소드를 사용하면 반환할 객체의 클래스를 자유롭게 선택 할 수 있는 유연성을 가질 수 있음.
```java
public interface Car {
    static Car Spark() {
        return new Spark();
    }

    static Car Sonata() {
        return new Sonata();
    }

    void drive();
}

class Spark implements Car {
    public void drive() {
        System.out.println("경차입니다.");
    }
}

class Sonata implements Car {
    public void drive() {
        System.out.println("중형차입니다.");
    }
}
```
-> 반환하는 객체(Spark/Sonata)가 Car 인터페이스를 구현하고 있으므로 정상 반환


### 4. 입력 매개변수에 따라 다른 클래스의 객체를 반환할 수 있음.
```java
public interface Car {
    void drive();

    static Car carSizeCheck(int carSize)
    {
        if(carSize < 100)
            return new Spark();
        else
            return new Sonata();
    };
}
```
인터페이스에 정적메소드를 추가하여, 자동차 사이즈에 따라 인스턴스가 유동적으로 생성되도록 정적 팩토리 메소드 셋팅

```java
public class MainCar{
    public static void main(String[] args) {
        Car car = Car.carSizeCheck(50);

        car.drive();

    }
}
```
-> 매개변수가 100 이하인 경우 Spark 객체 생성 / 100 이상인 경우 Sonata 객체 생성
-> 입력된 매개변수에 따라 결과값이 바뀌는 것을 알 수 있음.

### 5. 정적 팩토리 메소드를 작성하는 시점에는 반환할 객체의 클래스가 존재하지 않아도 됨.
 하단의 예제와 같이 메소드와 리턴 타입만 정해두고 실제 반환할 클래스는 나중에 구현해서 사용할 수 있으므로 유연성이 높음.
```java
private Class<?> nextProviderClass() {
    return Class.forName(cn, false, loader);
}
```

## 정적 팩토리 메서드의 단점 
- 상속을 하려면 생성자의 접근제한자가 public or protected 여야 하는데 정적 팩토리 메서드를 사용하면 하위 클래스를 생성할 수 없음.
  (정적 팩토리 메소드는 일반적으로 생성자를 private로 선언하기 때문)
- 일반적으로 생성자는 클래스 상단에 선언이 되어있기 때문에 인스턴스 생성 방법을 찾기 쉬우나, 정적 팩토리 메소드로 인스턴스를 생성하는 경우 메소드마다 명칭도 다르고, 각 메소드 별로 생성자의 유형이 다를 수 있기 때문에, 널리 알려진 메소드 명명방식이 아니라면 개발자가 정적 팩토리 메소드에 대한 정보를 알아야 인스턴스 생성이 가능.