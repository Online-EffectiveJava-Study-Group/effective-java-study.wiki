# 아이템 62. 다른 타입이 적절하다면 문자열 사용을 피하라.
- 문자열(String)은 다양한 데이터 타입을 표현할 수 있다.
- 그러나 의도하지 않은 용도로 문자열을 사용하는 것은 적절하지 않다.

## 문자열을 쓰지 말아야 할 사례
### 문자열은 다른 값 타입을 대신하기에 적합하지 않다.
- 입력받을 데이터가 진짜 문자열인 경우에만 String타입을 사용하는 것이 좋다.
### 문자열은 열거 타입을 대신하기에 적합하지 않다.
- 문자열 상수를 열거할 경우에는 문자열보다는 열거 타입이 월등히 낫다.
- 문자열 열거패턴
```java
public static final String APPLE_FUJI           = "apple fuji";
public static final String APPLE_PIPPIN         = "apple pippin";
public static final String APPLE_GRANNY_SMITH   = "apple granny smith";
```
- 열거 타입
```java
public enum APPLE { FUJI, PIPPIN, GRANNY_SMITH }
```
### 문자열은 혼합 타입을 대신하기에 적합하지 않다.
- 여러 요소가 혼합된 데이터를 하나의 문자열로 표현하는 것은 좋지 않다.
  #### ex) 전화번호 = 지역번호 + "-" + 국번호 + "-" + 가입자개인번호
- 위 예제의 경우와 같이 각각의 변수들에 대해서 올바른 값이 들어가지 않고, '-'와 같은 구분자가 하나라도 들어간다면 의도치 않은 결과를 초래할 수 있다.
- 또한 각 요소들을 개별로 접근하려면 문자열을 파싱해야 해서 느리고 오류 가능성도 높기 때문에, <br>
  이와 같은 경우 전화변호 전용 클래스를 새로 만들어서 각각의 변수로 관리하는 것이 좋은 방법이 될 수 있다.
```java
class PhoneNumber {
   private int regionNum;
   private int dialNum;
   private int personalNum;

   ...
}
```
### 문자열은 권한을 표현하기에 적합하지 않다.
- 권한을 문자열로 표현하는 경우가 종종 있는데 옳지 않은 방법이다.
  #### 예시 : 스레드 지역변수 기능 설계
- 각 스레드가 자신만의 변수를 갖도록 기능 설계
- 잘못된 예시
```java
public class ThreadLocal {
    private ThreadLocal() { }
    
    public static void set(String key, Object value) {
        //현 스레드의 값을 키로 구분해 저장;
    }
        
    public static Object get(String key)
    {
        //(키가 가리키고 있는) 현 스레드의 값을 반환;
    }
}
```
#### 문제점
- 스레드 구분용 문자열 키가 전역변수를 저장하는 메모리 공간에서 공유됨.
- 만약 각 클라이언트가 서로 소통하지 못하여, 동일한 키를 사용하게 된다면 의도치 않게 같은 변수를 공유하게 되어 두 클라이언트 모두 제대로 기능하지 못함.
- 악의적인 클라이언트가 의도적으로 같은 키를 사용하여 다른 클라이언트가 선언한 값을 가져올 수 있음.

#### 해결방법
- KEY를 문자열로 쓰는 것이 아니라 위조할 수 없는 키로 사용
```java
public class ThreadLocal {
    private ThreadLocal() {}

    //Key 클래스 자체를 키로 사용
    public static class Key {
        Key() {}
    }

    // 위조 불가능한 고유 키를 생성
    public static Key getKey() {
        return new Key();
    }

    public static void set(Key key, Object value);
    public static Object get(Key key);
}
```
