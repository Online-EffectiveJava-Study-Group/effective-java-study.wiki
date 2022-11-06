## 아이템 31. 한정적 와일드카드를 사용해 API 유연성을 높이라.

### 불공변(invariant)

제너럴에서 서로 다른 타입 List<Type1>은 List<Type2>의 하위 타입도 상위 타입도 아니다. 예를 들어 가장 상위 객체인 Object를 사용했을때 List<String>도 List<Object>의 하위 타입이 아니라는 뜻이다. 즉 서로 다른 타입 Type1과 Type2가 있을때 List<Type1>은 List<Type2>의 하위 타입도 아니고 상위 타입도 아니라는 것을 불공변이라고 한다.



```java
//불공변 예제 - 아래와 같이 사용이 불가능하다.
ArrayList<String> strings = new ArrayList<Object>();
ArrayList<Object> objects = new ArrayList<String>();

//공변 예제
Object[] objects = new String[1];
```



List<Object>에는 어떤 객체든 넣을 수 있지만 List<String>에는 문자열만 넣을수 있다. 즉 List<String>은 List<Object>가 하는 일을 제대로 수행하지 못하니 하위타입이 될 수 없다.(리스코프 치환 원칙에 어긋난다.)



Stack을 예로 들어 메서드를 추가한다고 했을때 메서드는 컴파일이 되지만 문제가 있다.

```java
public void pushAll(Iterator<E> src){
	for (E e : src)
		push(e);
}
```

Stack<Number>로 선언한 후 pushAll(intVal) 을 호출했을때 (intVal은 Integer) Integer는 Number의 하위 타입이니 잘 동작해야 할 것으로 보이지만 실제로는 오류 메세지가 뜬다.

 **매개변수화 타입이 불공변이기 때문이다.**



### 한정적 와일드카드 (Bounded Wildcard)

* 한정적 와일드카드(Bounded Wildcard)
  * 특정 타입을 제한한다는 뜻으로 <T extends Number>와 같은 것이다.
* 비한정적 와일드 카드(Unbounded Wildcard)
  * ? 와 같은 타입으로 어떤 타입이 들어오더라도 관계가 없다는 뜻이다.



자바는 이런 상황에 대처할 수 있는 한정적 와일드카드 타입이라는 특별한 매개변수화 타입을 지원한다. pushAll의 입력 매개변수 타입은 'E의 Iterable'이 아니라 'E의 하위 타입이 Iterable'이어야 하며, 와일드 카드 타입 Iterable<? extends E>가 정확히 이런 뜻이다.

와일드카드 타입을 사용하도록 pushAll메서드를 수정하면



```java
public void pushAll(Iterable<? extends E> src){
	for(E e : src)
		push(e);
}
```

위와 같이 메서드를 선언하여 타입 안전하게 사용이 가능하다. pushAll과 대응되는 popAll 메서드를 작성해보자.



Stack<Number>의 원소를 Object용 컬렉션으로 옮긴다고 해보면 다음과 같이 작성할 수 있다.

```java
public void popAll(Collection<E> dst){
	while (!isEmpty())
		dst.add(pop());
}
```

해당 경우에도 'Collection<Object>는 Collection<Number>의 하위 타입이 아니다'라는 오류가 발생한다. 이 경우에도 와일드카드 타입으로 해결해보면 popAll의 입력 매개변수 타입이 'E의 Collection'이 아니라 'E의 상위 타입의 Collection'이어야 한다(모든 타입은 자기 자신의 상위 타입이다.) 와일드카드 타입을 사용한 Collection<? super E>가 이런 의미이다.



```java
public void popAll(Collection<? super E> dst){
	while (!isEmpty())
		dst.add(pop());
}
```

위와 같이 작성하면 컴파일이 된다.



### 한정적 와일드 카드 타입을 사용해야하는 경우

###### 원소의 생산자나 소비자용 입력 매개변수 일 때

(생성자란 입력 매개변수로부터 이 컬렉션으로 원소를 옮겨 담는다는 뜻

소비자란 컬렉션 인스턴스의 원소를 입력 매개변수로 옮겨 담는다는 뜻)

###### 원소가 생산자와 소비자 역할을 동시에 사용하지 않을 때, 이는 타입을 정확히 지정해야 하는 상황이다.

###### 즉 유연성을 극대화 하기 위해서다.

**유연성을 극대화하려면 원소의 생산자나 소비자용 입력 매개변수에 와일드카드 타입을 사용하라.**

> **펙스(PECS) : producer-extends, consumer-super**

매개변수화 타입 T가 생산자라면 <? extends T>를 사용하고, 소비자라면 <? super T>를 사용하라. Stack 예에서 사용한 것처럼 pushAll의 src 매개변수는 Stack이 사용할 E 인스턴스를 생산하므로 타입을 Iterabla<? extends E>로 사용해야한다. 반면, popAll의 dsr 매개변수는 Stack으로부터 E 인스턴스를 소비하므로 dst의 적절한 타입은 Collection<? Super E>이다. PECS 공식은 와일드카드 타입을 사용하는 기본 원칙이다.



위 원칙에 따르는 예제를 더 들어보면

```java
List<Integer> IntegerList = List.of(1,2,3,4);

public Chooser(Collection<T> choices)
Chooser<Number> chooser = new Chooser<>(integers); //불가능

public Chooser(Collection<? extends T> choices)
Chooser<Number> chooser = new Chooser<>(integers); //가능
```

아래 한정적 와일드카드 타입을 사용한 경우에는 생성자에 List<Integer>등의 경우에도 입력이 가능하다. 한정적 와일드카드 타입을 사용하여 T와 T의 하위 클래스를 올 수 있게 했기 때문이다.



```java
public static <E> Set<E> union(Set<E> s1, Set<E> s2)

public static <E> Set<E> union(Set<? extends E> s1, Set<? extends E> s2) //가능

Set<Integer> integers = Set.of(1,3,5);
Set<Double> doubles = Set.of(2.0, 4.0, 6.0);
Set<Number> numbers = union(integers, doubles);
```





### 정리

조금 복잡하더라도 와일드카드 타입을 적용하면 API가 훨씬 유연해진다. 그러니 널리 쓰일 라이브러리를 작성한다면 반드시 와일드카드 타입을 적절히 사용해줘야 한다. PECS 공식을 기억하자.

