# 아이템 34. int 상수 대신 열거 타입을 사용하라

- 열거타입 성능은 정수 상수와 별반 다르지 않으므로
- 필요한 원소를 컴파일타임에 알 수 있는 상수집합이라면 열거타입을 사용하자.
- 나중에 변경되더라도 바이너리 수준에서 호환되도록 설계되어 있다.
  - 추가시 재컴파일 불필요
  - 삭제시 해당 상수를 참조하는 코드에서만 런타임오류, 재컴파일시 컴파일오류 발생



## 안티패턴 : 정수/문자열 열거 패턴

### 상수열거패턴

- 정수 열거 패턴
  - 자바가 별도 이름공간을 지원하지 않기 때문에, 접두어를 써서 이름 충돌을 방지하고 있다.
  - 상수의 값을 바꾸려면 다시 컴파일해야한다. 
  - 출력/디버깅시 어떤 의미의 값인지 이해하기 어렵다.
  - 같은 그룹의 상수를 순회하는 방법도 마땅치 않고, 그 수를 알기도 어렵다.

```java
public static final int APPLE_FUJI = 0;
public static final int APPLE_PIPPIN = 1;
public static final int APPLE_GRANNY_SMITH = 2;

public static final int ORANGE_NAVEL = 0;
public static final int ORANGE_TEMPLE = 1;
public static final int ORANGE_BLOOD = 2;
```

- 문자열 열거패턴
  - 상수가 저장된 변수 대신 값을 하드코딩하는 경우가 생긴다.
  - 유지보수를 어렵게 하고 오타가 있더라도 컴파일시 알 수 없다. 
  - 문자열 비교에 따라 성능이 저하된다.

```java
public static final String APPLE_FUJI = "0";
public static final String APPLE_PIPPIN = "1";
public static final String APPLE_GRANNY_SMITH = "2";
```

### 상수별 분기처리

- switch 분기로 상수별로 다른 로직을 수행하기

```java
public enum Operatino{
  PLUS, MINUS, TIMES, DIVIDE;
  
  public double apply(double x, double y){
    switch(this){
      case PLUS: return x + y;
      case MINUS: return x - y;
      case TIMES: return x * y;
      case DIVIDE: return x / y;
    }
    throw new AssertionError("알 수 없는 연산: " + this);
  }
}
```

### 상수별 메서드 유지관리

- 상수별 메서드 구현 및 유지보수 방법
  - 요일별 일당계산로직을 주중/주말로 변경한다고 할때
  - 새로운 상수가 추가되면 // 아래 방법은 코드가 장황해져 추천하지 않는다.
    1. 모든 상수에 대하여 각각 메서드를 구현한다.
    2. 상수 메서드에서는 enum 정적 필드에 정의된 메서드를 호출만 하게끔 구현해준다.



## 권장패턴 : `enum` 타입 사용

### 열거타입

- 자바의 열거타입
  - 완전한 클래스이며, 상수 하나당 자신의 인스턴스를 하나씩 만들어 public static final 필드로 공개한다.
  - 열거타입은 밖에서 접근할 수 있는 생성자를 제공하지 않으므로 final이며, singleton이다.

```java
public enum Apple { FUJI, PIPPIN, GRANNY_SMITH }
public enum Orange { NAVEL, TEMPLE, BLOOD }
```

- 열거타입의 이점
  - 열거타입은 `컴파일타임 타입 안전성`을 제공한다.
    - 위 Apple 열거타입을 매개변수로 받는 메서드를 선언하면, 
    - Orange를 건네면 컴파일시 오류를 알수있다.
  - 열거타입은 `각자 이름공간`이 있어서 같은 상수도 공존할 수 있다.
  - 열거타입에 새로운 상수를 추가하거나 순서를 바꿔도 `다시 컴파일하지 않아도 된다`.
    - 공개되는 것은 오직 필드의 이름뿐이라 상수 값이 클라이언트로 컴파일되어 각인되지 않는다.
  - 열거타입의 `toString` 메서드로 출력/디버깅시 적합한 문자열을 만들어준다.

- 열거타입에 메서드와 필드를 추가하기
  - 아래와 같이 생성자를 작성하여, enum에 정의된 상수로 필요한 연산을 수행할 수 있다.
  - 아래코드로 싱글톤이 보장될까? <<<< :triangular_flag_on_post:

```java
@Getter
public enum Planet {
    EARTH(5.975e+24, 6.378e6)
	  MARS (6.419e+23, 3.393e6)

    private final double mass; // 질량
    private final double radius; // 반지름
    private final double surfaceGravity; // 표면중력
  
    private static final double G = 6.67300E-11; //중력상수
  
    Planet(double mass, double radius){
      this.mass = mass;
      this.radius = radius;
      surfaceGravity = G * mass / (radius * radius);
    }
  
    public double surfaceWeight(double mass){
      return mass * surfaceGravity; // F = ma
    }
}
```

- 열거타입에 정의된 상수들의 값을 배열로 조회하기
  - values 정적 메서드로 열거타입에 정의된 상수목록을 배열로 조회할 수 있다.
  - toString 메서드는 상수 이름을 문자열로 반환하므로 출력하기 용이하다.
- 열거타입에서 상수를 하나 제거한다면? <<<< :triangular_flag_on_post:
  - 제거한 상수를 참조하지 않으면 영향이 없고
  - 제거한 상수를 참조하면 런타임에 오류가 발생
  - 재컴파일하면 컴파일 오류가 발생한다

- 열거타입 접근제한자 설정
  - 선언된 클래스/패키지에서만 사용되면 private / package-private
  - 널리 쓰이는 경우 톱레벨 클래스로 만들고 public

### 상수별 메서드

- 상수별 메서드 구현을 활용해 분기처리하기
  - 상수이름 옆에 추상메서드를 각각 구현한다
  - 상수이름 옆에 코드가 붙어있으니, 새로운 상수를 추가할때 메서드 구현을 깜빡하지 않을 것이다
  - 또한 추상메서드이므로 구현하지 않았다면 컴파일시 오류로 알려준다

```java
public enum Operation {
  PLUS {public double apply(double x, double y){return x + y}};
  MINUS {public double apply(double x, double y){return x - y}};
  TIMES {public double apply(double x, double y){return x * y}};
  DIVIDE {public double apply(double x, double y){return x / y}};
  
  public abstract double apply(double x, double y);
}
```

```java
public enum Operation {
  PLUS("+") {public double apply(double x, double y){return x + y}};
  MINUS("-") {public double apply(double x, double y){return x - y}};
  TIMES("*") {public double apply(double x, double y){return x * y}};
  DIVIDE("/") {public double apply(double x, double y){return x / y}};
  
  private final String symbol;
  Operation(String symbol){this.symbol = symbol;}
  
  @Override public String toString() {return symbol;}
  public abstract double apply(double x, double y);
}

//클라이언트코드
Operation.PLUS.apply(1, 2);
for(Operation o : Operation.values()){
  System.out.println(op.apply(1, 2));
}
```

- 상수이름으로 값을 조회하는 메서드 구현하는 방법 ( fromString / stringToEnum )
  - stringToEnum 맵은 열거타입 상수가 생성되고 정적필드가 초기화될때 생성된다.
  - 열거타입의 생성자가 실행되는 시점에는 정적필드가 초기화되기 전이므로, 열거타입의 생성자는 정적 필드 중 오직 상수변수만 접근할 수 있다. `public static final`로 선언한 정적 변수에도 접근할 수 없다.
  - 따라서 stringToEnum를 빈 변수로 만들어놓고 생성자에서 상수를 순회하여 해당 맵에 접근하면 null 예외가 발생한다.
  - Optional\<Operation>을 반환함으로써 클라이언트코드에 반환값이 없을 수도 있음을 알려준다

```java
private static final Map<String, Operation> stringToEnum = 
  Stream.of(values()).collect(toMap(Object::toString, e->e));

public static Optional<Operation> fromString(String symbol){
  return Optional.ofNullable(stringToEnum.get(symbol));
}
```

### 상수별 메서드 유지관리

- 상수별 메서드 구현 및 유지보수 방법
  - 요일별 일당계산로직을 주중/주말로 변경한다고 할때
  - 하위에 주중/주말 enum을 정의해, 해당 enum을 인수로 받는 메서드를 구현한다.
    - 이정도면 enum말고 class로 하는게 낫지않나? <<<< :triangular_flag_on_post:

```java
enum PayrollDay{
  MONDAY, TUESDAY ...
  
  private final PayType payType;
  
  PayrollDay(PayType payType) {this.payType = payType;}
  
  int pay(int minutesWorked, int payRate){
    return payType.pay(minutesWorked, payRate);
  }
  
  enum PayType {
		WEEKDAY {...}
    WEEKEND {...}
    int pay(int minsWorked, int payRate){
      int basePay = .....
    }
  }
  
}
```