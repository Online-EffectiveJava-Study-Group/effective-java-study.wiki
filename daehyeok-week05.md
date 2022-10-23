# 아이템 61. 박싱된 기본 타입보다는 기본 타입을 사용하라.
## 자바의 데이터 타입
- **기본타입 (Primitive type)** : int, long, short, double, char, boolean, byte, float
  > 실제 값을 변수에 저장
- **참조타입 (Reference type)** : 문자열, 배열, 열거, 클래스, 인터페이스 ...
  > 객체는 JVM의 Heap영역에 저장이 되고, 참조 타입의 변수는 Stack 영역에 객체의 주소값을 저장하여 객체를 사용할 때마다 참조변수에 저장된 객체의 주소를 불러와 사용

![image](https://user-images.githubusercontent.com/30307032/197387884-4ab2f5f8-050b-4495-ade2-dbe7405b5f20.png)

#### 각각의 기본타입에는 대응하는 참조 타입(박싱된 기본타입)이 하나씩 존재한다.
- int : Integer / double : Double / boolean : Boolean ...

## 오토박싱/오토언박싱
java 1.5 부터 기본타입과 박싱된 기본타입 간에 자동변환해주는 기능을 제공해주고 있음.
```java
int i = 10;
Integer j = i; //오토박싱

Integer j = new Integer(5);
int k = j; // 오토언박싱
```
그러나 둘 사이에는 분명한 차이가 있기 때문에, 사용에 주의를 기울여 선택이 필요하다.


## 기본타입과 박싱된 기본타입 차이점
1) 기본 타입은 값만 가지고 있으나, 박싱된 기본 타입은 값 + 식별성(Identity)을 갖는다.<br />
   즉, 박싱된 기본 타입의 두 인스턴스는 값이 같아도 서로 다르다고 식별될 수 있다.
   ```java
   new Integer(1) == new Integer(1) // false
   ```
2) 기본 타입의 값은 언제나 유효하나, 박싱된 기본 타입은 유효하지 않은 값 null을 가질 수 있다.
   ```java
   int i; //초기값 0
   Integer i; //초기값 null
   ```
3) 기본 타입이 박싱된 기본 타입보다 시간과 메모리 사용 면에서 더 효율적이다.


## 잘못 구현된 비교자 예제
```java
public class Main {
    public static void main(String args[]) {
        Comparator<Integer> naturalOrder = (i, j) -> (i < j) ? -1 : (i == j) ? 0 : 1;
        System.out.println(naturalOrder.compare(new Integer(1), new Integer(1))); // 1
    }
} 
```
1) 첫 번째 i < j 에 대한 연산 시, Integer타입인 i와 j는 기본타입 int로 변환되어 두 값을 비교한다.
2) 두 번째 연산 i == j에서도 false가 발생하게 된다.<br/>
   (i, j)의 타입이 Integer로 추론되기 때문에 i == j 연산이 이루어질 때 객체의 식별성 검사가 이루어져 false가 발생하기 때문이다.<br/>
   (i와 j는 내부 값은 같지만 서로 다른 객체이기 때문)

## 제대로 구현된 비교자
```java
Comparator<Integer> naturalOrder = (iBoxed, jBoxed) -> {
    int i = iBoxed, j = jBoxed; // 오토언박싱
    return i < j ? -1 : (i == j ? 0 : 1);
}
```

```java
public class Unbelievable {
    static Integer i;
    
    public static void main(String[] args) {
        if (i == 42) {
            System.out.println("믿을 수 없군");
        }
    }
}
```

i == 42를 검사하는 과정에서 NullPointerException을 던진다.
원인은 i가 리터럴 값인 42와 비교하는 과정에서 i는 오토언박싱을 수행한다.
하지만 i는 null이기 때문에 오토언박싱을 수행하는 과정에서 NullPointerException을 발생시키게 된다.

기본 타입과 박싱된 기본 타입을 혼용한 연산에서는 박싱된 기본 타입의 박싱이 자동으로 풀린다.
하지만 박싱된 기본타입이 null인 경우에는 NullPointerException이 발생하니 주의 해야 한다.

## 의도하지않은 오토박싱으로 인한 성능 저하
```java
public static void main(String[] args) {
    Long sum = 0L;
    for (long i = 0L; i < Integer.MAX_VALUE; i++) {
        sum += i; //sum이 오토언박싱되어 i와 연산되고 연산 후에 오토박싱되어 Long타입으로 변환된다.
    }
    System.out.println(sum);
}
```
위 코드는 sum을 Long으로 선언하였기 때문에 엄청난 성능상 안좋은 코드이다.
sum += i;를 수행하는 과정에서 sum이 long타입으로 언박싱되고 sum + i 연산이 이루어진다음 Long타입으로 오토박싱되기 때문이다.


## 박싱된 기본타입을 사용해야하는 경우
1) Collection의 원소, 키, 값으로 쓴다. <br/>
   Collection은 기본타입을 담을 수 없으므로 어쩔 수 없이 박싱된 기본타입을 사용해야 한다.
2) 제네릭(Generics) 타입을 이용하는 경우에도 박싱된 기본타입을 사용한다. <br/>
   제네릭 타입에서는 int, double과 같은 기본타입을 지원하지 않기 때문이다.
3) 리플렉션(Reflection)을 통해 메서드를 호출할 때에도 박싱된 기본타입을 사용한다.


## 정리
1) 기본 타입과 박싱된 기본 타입을 사용해야 한다면, 가능하면 기본 타입을 사용하는 것이 좋다.
2) 박싱된 기본 타입을 == 연산자로 비교한다면 객체의 식별성 검사가 이뤄지는데 개발자가 의도한 결과가 나오지 않을 가능성이 크다.
3) 기본 타입과 박싱된 기본 타입의 연산이 이루어지면, 박싱된 기본 타입이 언박싱되는데 박싱된 기본 타입이 null인 경우 NullPointerException이 발생한다.
4) 기본 타입을 Boxing하는 것은 필요없는 객체를 생성하는 부작용이 나올 수 있다.