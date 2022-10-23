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
1) **기본 타입**은 **값**만 가지고 있으나, **박싱된 기본 타입**은 **값** + **식별성(Identity)**을 갖는다.<br />
   즉, 박싱된 기본 타입의 두 인스턴스는 값이 같아도 서로 다르다고 식별될 수 있다.
   ```java
   new Integer(1) == new Integer(1) // false
   ```
2) 기본 타입의 값은 **언제나 유효**하나, 박싱된 기본 타입은 유효하지 않은 값 **null을 가질 수 있다**.
   ```java
   int i; //초기값 0
   Integer i; //초기값 null
   ```
3) 기본 타입이 박싱된 기본 타입보다 시간과 메모리 사용면에서 더 효율적이다.
