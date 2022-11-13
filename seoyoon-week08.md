## 아이템 46. 스트림에서는 부작용 없는 함수를 사용하라

스트림 패러다임의 핵심 계산을 일련의 반환(transformation)으로 재구성 하는 부분이다. 이때 각 변환 단계는 가능한 한 이전 단계의 결과를 받아 처리하는 **순수 함수**여야한다. 이때 순수 함수란 오직 입력만이 결과에 영향을 주는 함수를 말한다. 이렇게 하려면 (중간 단계, 종단 단계든) 스트림 연산에 건네는 함수 객체는 모두 부작용이 없어야 한다.



```java
Map<String, Long> freq = new HashMap<>();

try (Stream<String> words = new Scanner(file).tokens()) {
	words.forEach(word -> {
		freq.merge(word.toLowerCase(), 1L, Long::sum;
	});
}
```

위 코드는 스트림 코드를 가장한 반복적 코드이다. 스트림 API의 이점을 살리지 못했다. 이 코드는 길고 읽기 어렵고, 유지보수에도 용이하지 않다. 이 코드의 모든 작업이 종단 연산인forEach에서 일어나는데, 이때 외부 상태(빈도표)를 수정하는 람다를 실행하면서 문제가 생긴다.

위의 코드를 아래와 같이 개선할수 있다.

```java
Map<String, Long> freq = new HashMap<>();

try (Stream<String> words = new Scanner(file).tokens()) {
	freq = words.collection(groupingBy(String::toLowerCase, counting()));
}
```



이 코드는 수집기(collector)를 사용하는데, 스트림을 사용하려면 꼭 배워야 하는 새로운 개념이다. java.util.stream.Collectors  클래스는 메서드가 39개 있고, 그 중 타입매개변수가 5개가 되는 것도 있다.

### Collectors

- 수집기를 사용한다면 스트림의 원소를 쉽게 컬렉션으로 모을 수 있다.
- 대표적인 수집기 팩터리에는 `toList`, `toSet`, `toMap`, `groupingBy`, `joining`이 있다.
- 매개변수의 개수에 따라 다양한 기능을 제공한다.

Stream을 가장 간단하게 생각할 수 있는 개념으로 축소(reduction)전략을 캡슐화한 블랙박스 객체라고 생각하면 된다. 여기서 축소는 스트림의 원소들을 객체 하나에 취합한다는 뜻이다. 수집기가 생성하는 객체는 일반적으로 컬렉션이며, 그래서 "collector"라는 이름을 쓴다.

수집기를 사용하면 스트림의 원소를 쉽게 컬렉션으로 모을 수 있다. 수집기는 총 세가지로 toList(), toSet(), toCollection(collectionFactory)가 있다.

차례대로 리스트, 집합, 프로그래머가 지정한 컬렉션 타입을 반환한다.



빈도표에서 가장 흔한 단어 10개를 뽑아내는 스트림 파이프라인을 작성하면

```java
List<String> topTen = freq.keySet().stream()
	.sorted(comparing(freq::get).reversed())
	.limit(10)
	.collect(toList());
```

freq 맵의 키를 정렬후 reversed()로 역정렬 되도록 한다. 그 다음 10개를 뽑아내는 간단한 코드가 작성된 것을 볼 수 있다.



Collectors의 나머지 36개 메서드들에서 대부분은 스트림을 맵으로 취합하는 기능이다.





### toMap

- 스트림 원소를 키에 매핑하는 함수와, 값에 매핑하는 함수를 인수로 받아 맵을 반환한다.
  - 3개인 경우 충돌이 났을 때 병합하는 함수를 받는다.
  - 4개인 경우 맵 팩터리를 받는다. (특정 맵 구현체를 지정 가능)

```java
@Test
@DisplayName("1부터 9까지 제곱을 값으로 가지는 맵 생성")
void toMapTest() {
    Map<Integer, Integer> squareMap = new HashMap<>();
    for (int i = 1; i < 10; i++) {
        squareMap.put(i, i * i);
    }

    Map<Integer, Integer> result = IntStream.range(1, 10)
            .boxed()
            .collect(Collectors.toMap(Function.identity(), i -> i * i));

    assertThat(result).isEqualTo(squareMap);
}
```

### groupingBy

- 입력으로 분류 함수를 받아 출력으로는 원소들을 카테고리별로 모아 놓은 맵을 담은 수집기를 반환한다.
- 키값을 리스트 외의 값을 갖는 맵을 생성하게 하려면 아래와 같이 다운스트림 수집기도 명시해야 한다.
  - 스트림 수집기의 역할은 해당 카테고리의 모든 원소를 담은 스트림으로부터 값을 생성한다.
- 만약 생성하는 맵에 대한 팩터리를 지정하는 경우 인수 위치가 점진적 인수 목록 패턴에 어긋나니 주의하자.
  - 2번째가 맵 팩터리 3번째는 다운스트림 수집기를 받는다.

```java
@Test
@DisplayName("1의 자리 숫자로 그룹을 생성")
void groupingByTest() {
    List<Integer> list = Arrays.asList(1, 2, 3, 100, 123);

    Map<Integer, Long> collect = list.stream()
            .collect(groupingBy(i -> i % 10, counting()));

    assertThat(collect.get(3)).isEqualTo(2);
}
```

### joining

- `CharSequence` 인스턴스의 스트림에만 적용할 수 있다.
- `joining`은 단순하게 원소들을 연결하는 수집기를 반환한다.
- 인수 3개짜리 `joining`은 접두문자, 구분문자, 접미문자를 인수로 받는다.

```java
@Test
@DisplayName("스페이스바를 단어 사이에 넣어준다.")
void joiningTest() {
    List<String> list = Arrays.asList("안녕", "오늘도", "수고했어");
    String collect = list.stream().collect(Collectors.joining(" "));

    assertThat(collect).isEqualTo("안녕 오늘도 수고했어");
}
```

## 정리

- 스트림 파이프라인의 핵심은 부작용 없는 함수 객체에 있다.
- `forEach`는 계산 자체에는 이용하지 말아야 한다.
- 스트림을 올바르게 사용하려면 수집기를 잘 사용해야한다.
- 다양한 수집기가 있으니 잘 찾아보고 적절한 것을 사용하자!

