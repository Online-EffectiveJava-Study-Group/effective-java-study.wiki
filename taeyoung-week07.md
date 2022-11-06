# 아이템 39. 명명 패턴보다 애너테이션을 사용하라

- 어노테이션이 왜 좋은지, 만약 어노테이션이 없었다면 어땠을지 생각해보게 됨.
  - `@Override` : 메서드 재정의 
  - `@Getter`, `@Setter` : Lombok 라이브러리에서 코드 자동생성 
  - `@Controller`, `@Service` : Spring 프레임워크 구성요소 나타낼때

  

## 안티패턴 : 명명패턴을 사용하면 안좋다

- JUnit2는 이름이 test로 시작하는 메서드를 테스트했다.
- JUnit3부터는 `@Test` 어노테이션을 사용했다.

- **명명패턴을 적용하면 이런 단점들이 있다.**
  - :one: 첫째로, 오타가 나면 안된다
    - JUnit은 테스트 메서드 이름을 test로 시작하게 했는데, `tsetSafety`으로 지으면 건너뛰어 버린다.
    - 틀렸다는 오류메시지도 나오지 않고, 테스트가 수행되지도 실패하지도 않아 '성공'했다고 인식한다
  - :two: 둘째로, 꼭 필요한 곳에만 쓰인다는 보증이 없다
    - 클래스 이름을 TestSafety으로 지어 JUnit에 전달해도 건너뛰어 버린다
    - 역시나 틀렸다는 오류메시지도 나오지 않는다
  - :three: 셋째로, 명명패턴으로는 매개변수를 전달할 방법이 마땅치 않다
    - 특정 예외를 던져야 성공하는 테스트에서, 기대하는 예외 타입을 메서드 이름에 덧붙인다면
    - 테스트를 진행하기 전까지 메서드 이름에 붙은 문자열이 예외인지 아닌지도 알 방법이 없다
    - 해당 예외이름이 유효한지도 컴파일러는 알지 못한다

  

## 권장패턴 : 어노테이션을 쓸수 있으면 어노테이션을 쓰자

```java
package Chapter39;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Test {
}
```

- 어노테이션은 위와 같이 정의한다
  - `@Retention` : @Test 어노테이션이 런타임에도 유지되어야 한다는 표시
  - `@Target` :@Test 어노테이션이 메서드 선언에만 사용되어야 함
  - '매개변수가 없는 정적 메서드 전용'이라는 제약을 컴파일러에서 강제하려면, 
    - 리플렉션 API를 사용해 적절한 어노테이션 처리기를 직접 구현해야 한다.
    - `element.getModifiers().contains(Modifier.STATIC);`
    - [6장/39\_명명\_패턴보다\_에너테이션을\_사용하라\_김민걸.md](https://github.com/Meet-Coder-Study/book-effective-java/blob/main/6장/39_명명_패턴보다_에너테이션을_사용하라_김민걸.md)

- 어노테이션의 장점
  - :one: @Test 말고 @Tset으로 오타를 내면 컴파일러가 알려준다
  - :two: 메서드 선언 외 프로그램 요소에 잘못달면 컴파일 오류를 내준다
  - :three: 아래와 같은 코드로 매개변수를 전달할 수도 있다.

```java
package Chapter39;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Throwable> value();
}
```

```java
package Chapter39;

public class Sample2 {
    //의도한 예외를 발생시키는 코드
    @ExceptionTest(ArithmeticException.class)
    public static void m1() {
        int i = 0;
        i = i / i;
    }

    //의도하지 않은 예외를 발생시키는 코드
    @ExceptionTest(ArithmeticException.class)
    public static void m2() {
        int[] a = new int[0];
        int i = a[1];
    }

    //예외가 발생하지 않는 코드
    @ExceptionTest(ArithmeticException.class)
    public static void m3() {}
}
```

```java
package Chapter39;

import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

public class RunTest {
    public static void main (String[] args) throws Exception {
        runExceptionTest(new String[]{"Chapter39.Sample2"});
    }

    //코드 39-4
    public static void runExceptionTest(String[] args) throws Exception {
        int tests = 0, passed = 0;

        //클래스 이름을 받아온다
        //패키지 이름을 포함해서 전달하면 된다
        Class<?> testClass = Class.forName(args[0]);

        //클래스에 선언된 메서드를 받아온다
        for (Method m : testClass.getDeclaredMethods()){

            //메서드에 어노테이션이 붙어있는지 확인한다
            if (m.isAnnotationPresent(ExceptionTest.class)) {
                tests++;
                try {
                    //해당 메서드를 실행해보고, 성공하면 passed+1
                    m.invoke(null);
                    passed++;
                } catch (InvocationTargetException wrappedExc) {
                    //메서드 내부에서 예외발생한 경우
                    //InvocationTargetException는 Reflection으로 호출한 메서드에서 발생한 예외를 감싼 예외클래스
                    //e.printStackTrace() 하면 어디서/어떤 예외가 발생했는지 알수 없고, e.getCause()로 확인해야한다
                    Throwable exc = wrappedExc.getCause();
                    Class<? extends Throwable> excType = m.getAnnotation(ExceptionTest.class).value();
                    if (excType.isInstance(exc)) {
                        passed++;
                    } else {
                        System.out.printf("테스트 %s 실패: 기대한 예외 %s, 발생한 예외 %s%n", m, excType.getName(), exc);
                    }
                } catch (Exception exc) {
                    //현재 테스트코드에서 예외발생한 경우
                    System.out.println("잘못 사용한 @Test: " + m);
                }
            }
        }

        //테스트 결과를 출력한다
        System.out.printf("성공: %d, 실패: %d%n", passed, tests - passed);
    }
```

- 매개변수를 전달할 때는

  - **배열을 사용할 수도 있고**

    - value()의 반환값타입을 배열로 만들고

    - 어노테이션 옆에 중괄호로 감싸 배열 원소를 전달하면 된다

      ```java
      //정의부
      public @interface ExceptionTest {
        Class<? extends Throwable>[] value();
      }
      
      //클라이언트코드
      @ExceptionTest({IndexOutOfBoundsException.class, NullPointerException.class})
      ```

  - **@Repeatable 메타 어노테이션을 사용할 수도 있다**

    - 어노테이션을 정의할 때 @Repeatable을 달아두면, 여러 번 달 수 있다

    - 정의할때 주의할점

      - @Repeatable을 단 어노테이션을 반환하는 '컨테이너 어노테이션'을 하나더 정의
      - @Repeatable에 이 컨테이너 어노테이션 class 객체를 매개변수로 전달해야한다
      - 컨테이너 어노테이션에는 내부 어노테이션 타입 배열을 반환하는 value 메서드 정의
      - 컨테이너 어노테이션에 적절한 보존정책@Retention과 적용대상@Target을 명시

    - 사용할때 주의할점 : 반복 가능한 어노테이션을 몇번 달았는지 상관없이 모두 검사하려면 반복가능/컨테이너 어노테이션을 따로따로 확인해야 한다.

      | 구분                | 반복가능<br />어노테이션 | 컨테이너<br />어노테이션 |
      | ------------------- | ------------------------ | ------------------------ |
      | getAnnotationByType | 가져온다                 | 가져온다                 |
      | isAnnotationPresent | 여러번 달았을때 : 무시   | 한번만 달았을때 : 무시   |

      ```java
      if (m.isAnnotationPresent(ExceptionTest.class) || m.isAnnotationPresent(ExceptionTestContainer.class)) tests++;
      ```

​    

## 그리고 한 가지 더

- 아래와 같은 Enum 정적 필드를 생성자에서 초기화하려고 하면 컴파일오류가 발생한다(p.216)

```java
private static final Map<String, Operation> stringToEnum = 
  Stream.of(values()).collect(toMap(Object::toString, e->e));
```

- 열거타입 생성자가 실행되는 시점에는 정적 필드들이 초기화되기 전이다.
- 열거타입의 상수들도 정적 필드로 선언되므로, 열거타입 생성자에서 같은 열거타입의 다른 상수에 접근할 수 없다.

  

## 업무에 적용해본 사례 공유

### [아이템7] 자바기반 솔루션 메모리관리 : `객체참조` > `GC` >` jmap`

- :dizzy_face: 자바기반 솔루션에서 OOM 이슈가 발생했다.
- **사용하지 못한 것 같은 원칙**
  - 아이템 7. 다 쓴 객체 참조를 해제하라
    - 서버 메모리는 실시간 모니터링이 되는데 솔루션 내부 힙메모리는 모니터링이 안된다(기능이 없음)
    - 솔루션 내부를 고칠수는 없고, 모니터링도 제대로 안된다
- **그런데 도움이 된 것**
  - [아이템 7 - 다 쓴 객체 참조를 해제하라 / 그리고 조금더 알아보기](https://github.com/Online-EffectiveJava-Study-Group/effective-java-study/wiki/taeyoung-week02#그리고-조금더-알아보기)
  - GC부분을 공부하면서, Eden/Old 영역에 대한 개념을 찍먹했다
  - 프로세스ID 기준으로 jmap으로 메모리 단면을 떠서 볼 때 도움이 됐다
  - 그래서 솔루션에서는 메모리 모니터링/세부분석 기능을 제공하지 않는데, 이젠 할 수 있게 됐다
    - 🌱 : 메모리 모니터링.. 솔루션에서 안된다는데 어떡하죠
    - :sunglasses: : 자바기반이면 heap 다 떠볼 수 있어, 고민해봐~

  

### [아이템45,61/34,62] 배치프로그램 개발 : `스트림/박싱` > `toMap/forEach/filter, mapToLong`

- 특정 NAS에 접근해 사진 리사이징하는 배치를 개발했다.
  - 🌱 : 음.. 방향만 잡아주실 수 있나요?
  - :sunglasses: : 자바에서 파일 접근하면 락걸리니까 리사이징하고 엎어칠때 주의하고, 참고할 코드는 검색~
- **사용한 것 같은 원칙**
  - 아이템 45. 스트림은 주의해서 사용하라
    - File 객체에서 Walk로 해당 디렉토리내 파일경로 리스트를 스트림으로 반환/처리하는 코드
    - 스트림에서 toMap, forEach. filter 메서드를 알고 있으니까 코드를 편하게 짰다
  - 아이템 61. 박싱된 기본 타입보다는 기본 타입을 사용하라
    - 리사이징 로직 수행하기 전후로 디렉토리내 파일 용량을 체크해서 로그에 찍었는데
    - 처음에는 Long으로 reduce하다가, 아이템61이 생각나 mapToLong을 사용해 기본형 특화스트림으로 변경했다
- **사용하지 못한 것 같은 원칙**
  - 아이템 34. int 상수 대신 열거 타입을 사용하라
  - 아이템 62. 다른 타입이 적절하다면 문자열 사용을 피하라
    - 디렉토리경로, 리사이징 가로너비를 문자열로 전달받는다 (변수를 외부에서 입력)
  - 유효성 검사하는 코드를 추가했다