# 아이템48 스트림 병렬화는 주의해서 적용하라

https://foflzla12.gitbook.io/yoochul-kim/book_study/modern-java-in-action/7#7.3-spliterator

- 주류 언어 중, 동시성 프로그래밍 측면에서 자바는 항상 앞서갔다.
  처음 릴리스된 1996년 스레드, 동기화, wait/notify 지원
  자바 5, 동시성 컬렉션인 java.util.concurrent 라이브러리와 실행자(Executor) 프레임워크 지원
  자바 7, 고성능 병렬 분해(parallel decom-position) 프레임워크 fork-join 패키지 추가
  자바 8, parallel 메서드만 한 번 호출하면 파이프라인을 병렬 실행할 수 있는 스트림 지원
- 자바로 동시성 프로그램을 작성하기가 점점 쉬워지고는 있지만, 올바르고 빠르게 작성하는 일은 어렵다.
- 동시성 프로그래밍을 할 때는 안전성(**safety**)과 응답 가능(**liveness**) 상태를 유지하기위해 애써야한다.

## 스트림 병렬화가 어려운 사례

- 메르센 소수란?
  - 소수들 중 '2의 n승 빼기 1'로 표현되는 소수
  - 예
    - 소수: 2, 3, 5, 7, 11, ...
    - 메르센 소수: 3, 7, 31, 127, ...
- Probable Prime 뜻 = 소수
- 코드 분석
  - 메르센 소수를 만족하는 수들을 찾는다
  - 메르센 소수를 만족한다고 모두 소수가 아니다. (예, (2047)[https://metanumbers.com/2047]) 그래서 (isProbablePrime 사용해) 그 중 소수를 찾는다.
- 다음 코드가 병렬화가 가능할지 생각해보자.
  - 숫자 범위를 10k 단위로 쪼개서 계산?  
- parallel() 을 붙혀보면, 10초 정도면 끝나는 프로그램이 cpu 90%를 차지하다가 1시간이 지나 강제 종료가 된다
  - 오작동하여 safety를 잃었고, 응답 없어 종료되어 liveness를 잃었다. 
- 문제는 스트림 라이브러리가 이 파이프라인을 병렬화하는 방법을 찾지 못한다. 
- 병렬화가 안되는 코드 2가지 특징
  - 데이터 소스가 `Stream.iterate` 사용
  - 중간 연산으로 `limit`을 사용
    - 파이프라인 병렬화는 limit을 다룰 때 CPU 코어가 남는다면 원소를 몇 개 더 처리한 후 제한된 개수 이후의 결과를 버려도 아무런 해가 없다고 가정한다.
  - 아래 코드는 두 문제 모두 지님

```java
import java.math.BigInteger;
import java.util.stream.Stream;
import static java.math.BigInteger.*;

public class MersennePrimes {
    static Stream<BigInteger> primes() {
        return Stream.iterate(TWO, BigInteger::nextProbablePrime);
    }

    public static void main(String[] args) {
        // 20개 메르센 소수 생성 
        primes().map(p -> TWO.pow(p.intValueExact()).subtract(ONE))
                .filter(mersenne -> mersenne.isProbablePrime(50))
                .limit(20)
                .forEach(mp -> System.out.println(mp.bitLength() + ": " + mp));
    }
}
```

- 안전 실패는 병렬화한 파이프라인이 사용하는 mappers, filters, 혹은 프로그래머가 제공한 다른 함수 객체가 명세대로 동작하지 않을 때 벌어질 수 있다.
- Stream 명세는 이때 사용하는 함수 객체에 관한 엄중한 규약을 정의해놨다. Stream의 reduce 연산에 건네 지는 accumulator와 combiner 함수는 결합법칙을 만족하고,  간섭받지 않고, 상태를 갖지 않아야 한다 (associative, non-interfering, stateless)
- [[Stateful vs Stateless](https://stackoverflow.com/questions/45052161/what-is-the-difference-between-a-stateful-and-a-stateless-lambda-expression)](https://stackoverflow.com/questions/45052161/what-is-the-difference-between-a-stateful-and-a-stateless-lambda-expression)
  - stateless: state(상태)에 종속되지 않아 호출하면 항상 동일한 결과를 얻을 수 있는 함수

## 스트림 병렬화 효과가 좋은 예

@@@@@ Baeldung ([[When to Use a Parallel Stream in Java](https://www.baeldung.com/java-when-to-use-parallel-stream)](https://www.baeldung.com/java-when-to-use-parallel-stream)) 참고

- 대체로 스트림의 소스가 ArrayList, HashMap, HashSet, ConcurrentHashMap의 인스턴스거나 배열, int 범위, long 범위일 때 병렬화의 효과가 가장 좋다.
  - 좋은 이유?
    - 해당 자료구조들은 원소들을 순차적으로 실행할 때 `참조 지역성`(locality of reference)이 뛰어나다. (이웃한 원소의 참조들이 메모리에 연속해서 저장되어 있다는 뜻)
    - 해당 자료구조들은 데이터를 원하는 크기로 정확하고 손쉽게 나눌 수 있어, 일을 다수의 스레드에 분배하기 좋다는 특징이 있다.
      (나누는 작업은 Spliterator가 담당하며, Splitertor 객체는 Stream이나 Iterable의 Spliterator 메서드로 얻어올 수 있다.)
  - @@@@@@@@@@ [[Spliterator](https://foflzla12.gitbook.io/yoochul-kim/book_study/modern-java-in-action/7#7.3-spliterator)](https://foflzla12.gitbook.io/yoochul-kim/book_study/modern-java-in-action/7#7.3-spliterator)

> 참조 지역성이 낮으면 스레드는 데이터가 주 메모리에서 캐시 메모리로 전송되어 오기를 기다리며 시간을 낭비한다. 따라서 참조 지역성은 다량의 데이터를 처리하는 벌크 연산을 병렬화할 때 중요하다. 참조 지역성이 가장 뛰어난 자료구조는 기본 타입의 배열이다 (예, new int[]). 참조가 아닌 데이터 자체가 메모리에 연속해서 저장되기 때문이다.

- 직접 구현한 Stream, Iterable, Collection이 병렬화의 이점을 제대로 누리게 하고 싶다면 **Spliterator 메서드를 반드시 재정의**하고 결과 스트림의 병렬화 성능을 강도 높게 테스트하라.
- 스트림 안의 원소 수와 원소당 수행되는 코드 줄 수를 곱해서 `최소 수십만은 되어야 성능 향상`을 맛볼 수 있다.
- 보통 병렬 스트림 파이프라인도 공통의 포크, 조인풀에서 수행되므로 (같은 스레드 풀 사용), 잘못된 파이프라인 하나가 시스템의 다른 부분의 성능까지 악영향을 줄 수 있다.

## 스트림 파이프라인의 종단 연산

- 스트림 파이프라인의 종단 연산의 동작 방식 또한 병렬 수행 효율에 영향을 준다.

### 병렬화에 적합한 종단 연산

- 종단 연산 중 병렬화에 가장 적합한 것은 `축소(reduction)`다.
  축소는 파이프라인에서 만들어진 모든 원소를 하나로 합치는 작업으로, Stream의 reduce 메서드 중 하나, 혹은 min,max,count,sum 같이 완성된 형태로 제공되는 메서드 중 하나를 선택해서 수행한다. anyMatch, allMatch, noneMatch 처럼 조건에 맞으면 바로 반환되는 메서드도 병렬에 적합하다.

### 병렬화에 부적합한 종단 연산

- 가변 축소(mutable reduction)를 수행하는 Stream의 collect 메서드는 컬렉션을 합치는 부담이 커서 병렬화에 부적합하다.

## 스트림 파이프라인 병렬화가 효과를 발휘하는 사례

- 아래 코드는 스트림 파이프라인 병렬화 효과를 제대로 발휘하는 소수 계산 파이프라인 예제이다.

```java
public class ParallelPrimeCounting {
    //병렬화 전
    static long pi1(long n){
        return LongStream.rangeClosed(2, n)
                .mapToObj(BigInteger::valueOf)
                .filter(i -> i.isProbablePrime(50))
                .count();
    }

    //병렬화 후
    static long pi2(long n) {
        return LongStream.rangeClosed(2, n)
                .parallel()
                .mapToObj(BigInteger::valueOf)
                .filter(i -> i.isProbablePrime(50))
                .count();
    }

    public static void main(String[] args) {
        System.out.println(pi1(10_000_000));
    }
}
```

## 무작위 수 스트림과 병렬화

- 무작위 수들로 이뤄진 스트림을 병렬화하려거든 ThreadLocalRandom, Random 보다는 SplittableRandom 인스턴스를 사용하자.
  - @@@ [[SplittableRandom 링크](https://www.baeldung.com/java-generating-random-numbers)](https://www.baeldung.com/java-generating-random-numbers)
  - 
- SplittableRandom은 이를 위해 설계된 것이라 병렬화하면 성능이 선형으로 증가한다.