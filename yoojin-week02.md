# 아이템 58. 전통적인 for 문보다는 for-each 문을 사용하라

## 기존에 전통적인 방식의 for문

```java
// 컬렉션 순회하기
for(Iterator<Element> i = c.iterator(); i.hasNext()) {
  Element e = i.next();
  ... // e로 무언가를 한다
}
```

```java
// 배열 순회하기
for (int i = 0; i < a.length; i++) {
  ... // a[i]로 무언가를 한다.
}
```

반복자와 인덱스 변수는 모두 **코드를 지저분하게 하며**, 요소의 종료가 늘어나면 **오류가 생길 가능성이 높아진다**. 1회 반복에서 반복자는 세 번 등장하고 인덱스는 네 번 등장하고 있다. **혹시라도 잘못된 변수를 사용한다면 컴파일러가 잡아줄 수 없을 뿐더러**, **컬렉션이냐 배열이냐에 따라 코드 형태가 달라지고 있다.**

## for-each 문

> for-each 문의 정식 이름은 ‘향상된 for문’ 이다.
> 

반복자와 인덱스 변수를 사용하지 않아 **코드가 깔끔해지고 오류가 날 일이 없다**. 하나의 관용구로 컬렉션과 배열을 모두 처리할 수 있어서 어떤 컨테이너를 다루는지는 신경 쓰지 않아도 된다.

```java
// 컬렉션과 배열을 순회하는 올바른 관용구
for (Element e : elements) {
    ... //e로 무언가를 한다. 
}
```

콜론(:)은 "안의(in)"이라고 읽으면 된다.반복 대상이 컬렉션이든 배열이든 for-each 문을 사용해도 속도는 그대로다.

## 기존 for문에서 버그를 찾아보자

```java
// 버그를 찾아보자
enum Suit {CLUB, DIAMOND, HEART, SPACE}
enum Rank {ACE, DEUCE, THREE, FOUR, FIVE, SIX, SEVEN, EIGHT, NINE, TEN, JACK, QUEEN, KING}
...
static Collection<Suit> suits = Arrays.asList(Suit.values());
static Collection<Rank> ranks = Arrays.asList(Rank.values());

List<Card> deck = new ArrayList<>();
for (Iterator<Suit> i = suits.iterator(); i.hasNext()) {
  for (Iterator<Rank> j = ranks.iterator(); j.hasNext()) {
    deck.add(new Card(i.next(), j.next()));
  }
}
```

바깥 컬렉션(suits)의 반복자에서 next 메서드가 너무 많이 불린다.  마지막 줄의 i.next()는 숫자(Suit) 하나당 한 번씩만 불려야 하는데 안쪽 반복문에서 호출되는 바람에 카드(Rank)하나당 한 번씩 불리고 있다. → 숫자가 바닥난다면 **NoSuchElementException** 을 던질 것이다.

이 문제를 해결하려면 바깥 반복문에 바깥 원소를 저장하는 변수를 추가해야한다.

```java
// 예외를 고치는 방법
for (Iterator<Suit> i = suits.iterator(); i.hasNext()) {
  Suit suit = i.next();
  for (Iterator<Rank> j = ranks.iterator(); j.hasNext()) {
    deck.add(new Card(suit, j.next()));
  }
}
```

→ 문제는 고쳤지만 보기 좋진 않다! 

```java
for (Suit suit : suits) 
    for (Rank rank : ranks)
        deck.add(new Card(suit, rank));
```

for-each 문을 중첩하는 것으로 이렇게 간단히 해결 할 수 있다.

## for-each를 사용할 수 없는 상황

1. `파괴적인 필터링`
    - 컬렉션을 순회하면서 선택퇸 원소를 제거해야 하면, remove 메서드를 호출해야한다.
    - Java 부터는 Collection의 removeIf 메서드를 통해 컬렉션을 명시적으로 순회하는 일은 피할 수 있다.
        #### remove 와 removeIf의 차이
        #### remove
         ```java
            public E remove(int index)
         ```
         - [JDK레퍼런스 full code](http://hg.openjdk.java.net/jdk8/jdk8/jdk/file/tip/src/share/classes/java/util/ArrayList.java) -> remove 검색
          
        - 인자로 전달된 인덱스 위치의 아이템을 리스트에서 삭제되고, 그 객체는 리턴됩니다.
        - 예제
            ```java
            String[] fruitsArray = {"apple", "banana", "kiwi", "mango"};
                ArrayList<String>  fruits = new ArrayList<>(Arrays.asList(fruitsArray));
                System.out.println("all: " + fruits.toString());
                
                String returned = fruits.remove(2);
                System.out.println("remove(2): " + fruits.toString());
                System.out.println("returned: " + returned);
                
                //결과
                all: [apple, banana, kiwi, mango]
                remove(2): [apple, banana, mango]
                returned: kiwi
            ```
	
          > Java.util.ArrayList와 java.util.arrays.ArrayList로 다르게 구현되어 있다.  java.util.arrays.ArrayList는 고정된 사이즈의 리스트를 리턴하기 때문에, 리스트에 add/remove 등 수정이 필요한 경우는 Arrays.asList() 를 사용해서는 안된다.
            > 
            
      #### removeIf
            
         ```java
            public boolean removeIf(Predicate<? super E> filter)
         ```
            
         - [JDK레퍼런스 full code] (http://hg.openjdk.java.net/jdk8/jdk8/jdk/file/tip/src/share/classes/java/util/ArrayList.java)  ->removeIf 검색
               
       - 인자로 Predicate를 받는다. 즉, 람다 표현식으로 전달할 수 있으며, 리스트에서 아이템을 필터링하는 조건을 표현하고 있다.
       - 예제
                
            ```java
                List<Integer> numbers = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9));
                System.out.println("numbers: " + numbers.toString());
                
                numbers.removeIf(n -> (n % 3 == 0));
                System.out.println("numbers(after remove): " + numbers.toString());
                
                //결과
                numbers: [1, 2, 3, 4, 5, 6, 7, 8, 9]
                numbers(after remove): [1, 2, 4, 5, 7, 8]
          ```   
2. `변형`
    - 리스트나 배열을 순회하면서 그 원소의 값 일부 혹은 전체를 교체해야 하는 경우, 리스트의 반복자나 배열의 인덱스를 사용해야 한다.
3. `병렬 반복`
    - 여러 컬렉션을 병렬로 순회해야 한다면, 각각의 반복자와 인덱스 변수를 사용해 엄격하고 명시적으로 제어해야 한다.

## Iterable 인터페이스
- [Iterable 인터페이스란?](https://velog.io/@seangzui/Iterator-%EA%B3%BC-Iterable-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4)
- for-each문은 컬렉션과 배열은 물론 Iterable 인터페이스를 구현한 객체라면 순회 할 수 있다.
- Iterable을 처음부터 직접 구현하는 것은 까다롭지만, 원소들의 묶을 표현하는 타입을 작성해야 한다면, Iterable 을 구현하는 쪽으로 고민해보자

---

## 💡핵심정리

> 전통적인 for문과 비교했을 때 for-each문은 명료하고, 유연하고, 버그를 예방해준다. 성능 저하도 없다. 가능한 모든 곳에서 for문이 아닌 for-each문을 사용하자.
> 

### 참고

[https://codechacha.com/ko/java-collections-arraylist-removeif/](https://codechacha.com/ko/java-collections-arraylist-removeif/)

[https://dundung.tistory.com/170](https://dundung.tistory.com/170)