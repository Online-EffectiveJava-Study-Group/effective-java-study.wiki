# 아이템 37. ordinal 인덱싱 대신 EnumMap을 사용하라

- Enum의 ordinal 메서드는 필드가 선언된 순서를 반환한다.
- Enum을 키값으로 가지는 EnumMap이 있는데 성능도 좋다. ordinal로 배열 만들지 말고, EnumMap을 사용하자.



## 안티패턴 

### 1-1 Enum의 ordinal을 배열 인덱스로 삼기

- 아래와 같이 Enum을 사용해 한해살이, 여러해살이, 두해살이 식물을 표현한 코드가 있다.

```java
/**
 * 식물을 나타내는 클래스
 */
public class Plant {
    // 식물의 생애 주기를 관리하는 열거 타입
    enum LifeCycle {
        ANNUAL, // 한해살이
        PERENNIAL, // 여러해살이
        BIENNIAL // 두해살이
    }

    final String name;
    final LifeCycle lifeCycle;

    Plant(String name, LifeCycle lifeCycle) {
        this.name = name;
        this.lifeCycle = lifeCycle;
    }

    @Override
    public String toString() {
        return name;
    }
}
```

- 한해살이, 두해살이..로 분류하고 싶다.
  - 열거타입의 values로 필드리스트를 받아오고,
  - 필드별 ordinal을 인덱스로 삼은 Set 배열을 만들었다.
  - 각각의 Set에는 garden을 순회하며 enum의 ordinal로 알맞은 배열원소를 찾아 추가했다.

```java
System.out.println("============= 코드37-1 ===============");

//아래와 같은 리스트를
List<Plant> garden = new ArrayList<>();
{
    garden.add(new Plant("한해살이강아지풀", Plant.LifeCycle.ANNUAL));
    garden.add(new Plant("한해살이바나나", Plant.LifeCycle.ANNUAL));
    garden.add(new Plant("바이바이나무", Plant.LifeCycle.BIENNIAL));
    garden.add(new Plant("퍼러퍼러나무", Plant.LifeCycle.PERENNIAL));
}

//열거타입 값에 따라 다시 분류하고 싶다
//문제1) 
Set<Plant>[] plantSet = (Set<Plant>[]) new Set[Plant.LifeCycle.values().length];
for (int i=0; i<plantSet.length; i++){
    plantSet[i] = new HashSet<>();
}

for (Plant p : garden){
    plantSet[p.lifeCycle.ordinal()].add(p);
}

for(int i=0; i<plantSet.length; i++){
    //문제2) 
    //문제3) 
    System.out.printf("%s : %s%n", Plant.LifeCycle.values()[i], plantSet[i]);
}
```

- 문제1) 배열은 제네릭과 호환되지 않아 비검사 형변환을 수행해야 한다.
- 문제2) 배열은 각 인덱스의 의미를 모르므로 출력결과에 직접 레이블을 달아야 한다.
- 문제3) 인덱스가 유효한 범위인지 알 수 없다. 개발자가 보장해야 한다.



  ### 1-2 두 열거타입의 값을 매핑하기 위한 ordinal을 두번쓴 배열배열

- 아래와 같이 두 개의 열거타입을 연결하기 위해 ordinal을 두번 사용했다
  - 컴파일러는 ordinal과 배열 인덱스의 관계를 알 수 없다.
  - Phase나 Transition을 수정하며 TRANSITIONS 정적 배열을 함께 수정하지 않으면 오류가 발생한다.
  - 새로운 원소가 추가될때마다 배열의 크기가 제곱해서 커지고, null로 채워지는 칸도 늘어난다.

```java
public enum Phase {
    SOLID,
    LIQUID,
    GAS;

    public enum Transition {
        MELT,
        FREEZE,
        BOIL,
        CONDENSE,
        SUBLIME,
        DEPOSIT;

        private static final Transition[][] TRANSITIONS = {
                {null, MELT, SUBLIME},
                {FREEZE, null, BOIL},
                {DEPOSIT, CONDENSE, null}
        };

        public static Transition from(Phase from, Phase to) {
            return TRANSITIONS[from.ordinal()][to.ordinal()];
        }
    }
}
```



## 권장패턴 

### 2-1 enum을 키값으로 가지는 enumMap

- EnumMap을 사용하자. 
  - 열거타입을 키로 사용하도록 설계한 아주빠른 맵의 구현체이다.
  - 내부구현은 배열로 되어있어 성능상 제한도 없고, 추상화되어 제네릭도 지원한다.


```java
public EnumMap(Class<K> keyType) {
    this.keyType = keyType;
    keyUniverse = getKeyUniverse(keyType);
    vals = new Object[keyUniverse.length]; //내부는 배열이다!
}
```

```java
System.out.println("============= 코드37-2 ===============");

//아래와 같은 리스트를
List<Plant> garden = new ArrayList<>();
{
    garden.add(new Plant("한해살이강아지풀", Plant.LifeCycle.ANNUAL));
    garden.add(new Plant("한해살이바나나", Plant.LifeCycle.ANNUAL));
    garden.add(new Plant("바이바이나무", Plant.LifeCycle.BIENNIAL));
    garden.add(new Plant("퍼러퍼러나무", Plant.LifeCycle.PERENNIAL));
}

//열거타입에 따라 다시 분류하자
//Map처럼 보이지만, 내부는 배열로 구현되어있어 Map의 타입안정성과 배열의 성능을 모두 얻었다
Map<Plant.LifeCycle, Set<Plant>> plantMap = new EnumMap<>(Plant.LifeCycle.class);

//enum필드별로 해당하는 원소가 없더라도 맵을 생성한다
for(Plant.LifeCycle lc : Plant.LifeCycle.values()){
    plantMap.put(lc, new HashSet<>());
}
for(Plant p : garden) {
    plantMap.get(p.lifeCycle).add(p);
}

System.out.println(plantMap);
```

- 스트림을 사용해 Map을 만들수도 있다
  - 위 코드는 각 Enum타입별로 무조건 EnumMap을 만들지만
  - 아래 코드는 해당 Enum타입이 있을때만 EnumMap을 만든다는 차이가 있다

```java
EnumMap<Plant.LifeCycle, Set<Plant>> collect = garden.stream().collect(groupingBy(p -> p.lifeCycle, () -> new EnumMap<>(Plant.LifeCycle.class), toSet()));
        System.out.println(collect);
        System.out.println(Arrays.stream(garden.toArray(new Plant[]{})).collect(groupingBy(p -> p.lifeCycle, () -> new EnumMap<>(Plant.LifeCycle.class), toSet())));
```

  

### 2-2 동적으로  EnumMap으로 해결하기

- Transition을 알기위해서는 이전상태(from)와 이후상태(to)가 필요

- Map 두개를 중복해서 

  - 안쪽 맵은 이전상태와 TRANSITION을

  - 바깥 맵은 이후 이후 상태와 안쪽 Map을 연결

  - 맵을 {키, 값} 형태로 표현한다면 아래와 같음

    ```java
    {SOLID, { {LIQUID, MELT}, {GAS, SUBLIME} }
    ```

- 코드로 보면 아래와 같음

  - 이차원배열과 달리 null로 불필요한 공간을 차지하지도 않고
  - null exception도 나지 않음

```java
package com.company;

import java.util.EnumMap;
import java.util.Map;
import java.util.stream.Stream;

import static java.util.stream.Collectors.groupingBy;
import static java.util.stream.Collectors.toMap;

public enum Phase {
    SOLID, LIQUID, GAS;
    //SOLID, LIQUID, GAS, PLASMA;

    public enum Transition {
        MELT(SOLID, LIQUID), FREEZE(LIQUID, SOLID),
        BOIL(LIQUID, GAS), CONDENSE(GAS, LIQUID),
        SUBLIME(SOLID, GAS), DEPOSIT(GAS, SOLID);
        //IONIZE(GAS, PLASMA), DEIONIZE(PLASMA, GAS);

        private final Phase from;
        private final Phase to;

        Transition(Phase from, Phase to) {
            this.from = from;
            this.to = to;
        }

        //from으로 분류한 맵을 생성하고
        //그 맵의 값으로 to로 분류한 맵을 새로 생성한다
        //SOLID {}
        //LIQUID {}
        //GAS {}
        private static final Map<Phase, Map<Phase, Transition>> m =
                Stream.of(values()) // enum 타입 두 개를 매핑한 필드 리스트
                .collect(
                        groupingBy(
                                //classifier 키
                                t -> t.from,
                                //supplier 맵생성자, 어디에
                                () -> new EnumMap<>(Phase.class),
                                //collector 콜렉터, 어떻게 담을까?
                                toMap(
                                        t -> t.to, //키
                                        t -> t, //값
                                        (x, y) -> y, //병합 ????
                                        () -> new EnumMap<>(Phase.class) //어디에 저장
                                ))
                );
        /**
         * 위 코드는 마치 이중 for 문과 같다
         * for (Transition t : values) {
         *     m.put(t.from, new EnumMap<>(Phase.class));
         *     m.get(t.from).put(t.to, t);
         * }
         * */


        public static Transition from(Phase from, Phase to) {
            return m.get(from).get(to);
        }
    }
}
```



## 들어가기 전에

- **아이템35, ordinal 메서드 대신 인스턴스 필드를 사용하라**
  - 대부분의 열거타입 상수는 하나의 정수값에 대응된다
  - ordinal 메서드는 해당 상수가 몇번째 위치인지를 반환한다
  - 필드를 추가/삭제할때마다 전체 코드를 변경해야하므로 지양해야한다

- **enum의 인스턴스 / 싱글톤** 
  - 그동안 봐왔던 싱글톤객체는, HttpConnection 같이 하나의 유일한 객체
  - Enum이 보장하는 싱글톤은, 여러 final 필드를 가지는 유일한 객체

- 😵😵 아직 이해안됨.. 다음주에 다시 공부해오겠습니다. enum 필드이름으로 값을 조회하는 메서드 부연설명 / `fromString`, `stringToEnum`
  - [클래스 멤버 변수들의 초기화 순서](https://eyevsky.tistory.com/entry/Java-클래스-멤버-변수들의-초기화-순서)
