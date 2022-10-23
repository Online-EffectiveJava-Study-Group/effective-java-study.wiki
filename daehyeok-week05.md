# 아이템 61. 박싱된 기본 타입보다는 기본 타입을 사용하라.
## 자바의 데이터 타입은 크게 두 가지로 나눌 수 있다.
- 기본타입 (Primitive type) : int, long, short, double, char, boolean, byte, float
  #### 실제 값을 변수에 저장
- 참조타입 (Reference type) : 문자열, 배열, 열거, 클래스, 인터페이스 ...
  #### 객체는 JVM의 Heap영역에 저장이 되고, 참조 타입의 변수는 Stack 영역에 객체의 주소값을 저장하여 객체를 사용할 때마다 참조변수에 저장된 객체의 주소를 불러와 사용

![image](https://user-images.githubusercontent.com/30307032/197387884-4ab2f5f8-050b-4495-ade2-dbe7405b5f20.png)

### 각각의 기본타입에는 대응하는 참조 타입이 하나씩 존재한다.
- int : Integer / double : Double / boolean : Boolean ...

