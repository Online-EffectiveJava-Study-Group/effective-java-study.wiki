## 아이템 30. 이왕이면 제네릭 메서드로 만들라



### 제너릭의 특징 및 사용법

* 파라미터 타입이나 리턴 타입에 대한 정의를 외부로 미룬다.
* 클래스 혹은 메서드에 선언할 수 있다.
* 제너릭 선언 및 정의시에 타입의 상속관계를 지정할 수 있다.
* int, char등의 기본 타입이 아닌 래퍼클래스 타입을 제너릭으로 사용 가능하다.



#### 이왕이면 제네릭 메서드로 만들라

- 클래스 뿐만 아니라 메서드도 제네릭으로 만드는 것이 좋다.
- 대표적인 예로 매개변수를 받는 정적 유틸리티 메서드(Collections의 알고리즘 메서드 binarySearch, sort ...)이 보통 제너릭 메서드이다.



```java
public static <T extends Comparable<? super T>> void sort(List<T> list) {
    list.sort(null);
}

public static <T>
int binarySearch(List<? extends Comparable<? super T>> list, T key) {
    if (list instanceof RandomAccess || list.size()<BINARYSEARCH_THRESHOLD)
        return Collections.indexedBinarySearch(list, key);
    else
        return Collections.iteratorBinarySearch(list, key);
}
```



### 제너릭 메서드의 정의

```java
public static <T> Box<T> getBox(T o) { ...}
```



### 제네릭 메서드 작성 예시

```java
// 로 타입 사용 - 컴파일은 되지만, 경고가 발생한다.(타입이 안전하지 않기 때문에)
public static Set union(Set s1, Set s2) {
    Set result = new HashSet(s1);
    result.addAll(s2);
    return result;
}

// 제네릭 사용
public static <E> Set<E> union(Set<E> s1, Set<E> s2) {
    Set<E> result = new HashSet<>(s1);
    result.addAll(s2);
    return result;
}
```

- 메서드 선언에서 세 집합(입력 2개, 반환 1개)의 원소 타입을 타입 매개 변수로 명시한다.
  - 타입 매개변수 목록은 메서드의 제한자와 반환 타입 사이에 온다.
- 메서드 안에서도 타입 매개변수만 사용하게 수정하면 된다.

- union 메서드는 집합 3개의 타입이 모두 같아야 한다. 
- 제네릭은 런타임에 타입 정보가 소거되므로 하나의 객체를 어떤 타입으로든 매개변수화할 수 있다.
  - 하지만 이렇게 하려면 요청한 타입 매개변수에 맞게 매번 그 객체의 타입을 바꿔주는 정적 팩터리를 만들어야 한다(이를 **제네릭 싱글턴 패턴**이라고 한다.).
  - 제네릭 싱글턴 팩터리는 Collections.reverseOrder 같은 함수 객체나 Collections.emptySet 같은 컬렉션용으로 사용한다.
- 항등함수(identity function)를 담은 클래스를 만들고 싶다면 자바 라이브러리의 Function.identity를 사용하면 된다.
  - 항등함수 객체는 상태가 없다. 따라서 요청할 때마다 새로 생성하는 것은 낭비다.
  - 제네릭은 소거 방식을 사용하기 때문에 제네릭 싱글턴 하나면 항등함수를 만들기에 충분하다.





### 제네릭 싱글턴 팩터리 패턴

- 불변 객체를 여러 타입으로 활용할 수 있게 만들어야 할 때 제네릭 싱글턴 팩터리를 사용한다.

```java
public static final List EMPTY_LIST = new EmptyList<>();

@SuppressWarnings("unchecked")
public static final <T> List<T> emptyList() {
    return (List<T>) EMPTY_LIST;
}
```

- 위 코드는 제네릭 싱글턴 팩터리인 `Collections.emptyList()`이다.
- 제네릭은 런타임에 타입 소거되므로 하나의 객체를 어떤 타입으로든 매개변수화할 수 있다. 이렇게 하려면 요청한 타입 매개 변수에 맞게 매번 그 객체의 타입을 바꿔주는 정적 팩터리를 만들어야 한다.
  - 예) `Collections.reverseOrder`, `Collections.emptySet`



### 항등함수를 담은 클래스

- 제네릭 싱글턴 팩터리 패턴으로 입력 값을 수정 없이 그대로 반환하는 항등함수를 구현해보자
- 항등함수 객체는 상태가 없으니 요청할 때 마다 새로 생성하는 것은 낭비다.

```java
private static UnaryOperator<Object> IDENTITY_FN = (t) -> t;

@SuppressWarnings("unchecked")
public static <T> UnaryOperator<T> identityFunction() {
    return (UnaryOperator<T>) IDENTITY_FN;
}

public static void main(String[] args) {
        String[] strings = { "삼베", "대마", "나일론" };
        UnaryOperator<String> sameString = identityFunction();
        for (String s : strings)
            System.out.println(sameString.apply(s));

        Number[] numbers = { 1, 2.0, 3L };
        UnaryOperator<Number> sameNumber = identityFunction();
        for (Number n : numbers)
            System.out.println(sameNumber.apply(n));
    }
```

- 위와 같이 제네릭 싱글턴을 사용한다면, 항등함수를 타입별로 만들지 않아도 된다.

> 📌 UnaryOperator
>
> - `Type T`의 인자 하나를 받아, 동일한 `Type T` 객체를 리턴하는 함수형 인터페이스이다.



### 재귀적 타입 한정(recursive type bound)

- 자기 자신이 들어간 표현식을 사용하여 타입 매개변수의 허용 범위를 제한할 수 있다.
- 주로 타입의 자연적 순서를 정하는 `Comparable` 인터페이스와 함께 사용된다.

```java
public interface Comparable<T> {
    int compareTo(T o);
}
```

- `T`는 `Comparable<T>`를 구현한 타입이 비교할 수 있는 원소의 타입을 말한다.
- Comparable을 구현한 원소의 컬렉션을 입력받는 메서드들은 정렬이나 검색을 하거나, 최소값, 최대값을 구하는 식으로 사용된다.
  - 해당 기능을 구현하려면 모든 원소가 상호 비교되어야 한다.

```java
public static <E extends Comparable<E>> E max(Collection<E> c);
```

- 위 코드는 재귀적 타입 한정을 이용하여 상호 비교할 수 있음을 표현하고 있다.
- `<E extends Comparable<E>>`는 “모든 타입 E는 자기 자신과 비교할 수 있다” 라고 읽을 수 있다.

```java
public static <E extends Comparable<E>> E max(Collection<E> c) {
    if (c.isEmpty())
        throw new IllegalArgumentException("빈 컬렉션입니다.");

    E result = null;
    for (E e : c)
        if (result == null || e.compareTo(result) > 0)
            result = Objects.requireNonNull(e);

    return result;
}
```

- 재귀적 타입 한정을 이용해 정의한 메서드의 구현이다.
- 컬렉션의 담긴 원소의 자연적 순서로 최대값을 구하고 있다.



## 정리

- 명시적으로 형변환을 해야하는 메서드보다 제네릭 메서드가 안전하고 사용하기 편하다.
- 제네릭하게 만들면 기존 클라이언트는 그대로 둔 채 새로운 사용자에게 편의를 제공해줄 수 있다.