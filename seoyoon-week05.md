## 아이템 21. 인터페이스는 구현하는 쪽을 생각해 설계하라

자바 8 이후로는 인터페이스에서 메서드를 추가할 수 있다는 점이 가장 크게 바뀐 점이다.

하지만 인터페이스에서 디폴트 메서드를 사용했을때 위험한 점은 아직 남아있다.



### 디폴트 메서드 선언시 주의할점

디폴트 메서드를 선언하면, 그 인터페이스를 구현한 후 디폴트 메서드를 재정의하지 않은 모든 클래스에서 디폴트 구현이 쓰이게 된다. 따라서 기존 구현체들과 매끄럽게 연동이 되지 않을 우려가 있다. 




#### 디폴트 메서드

디폴트 메서드는 **인터페이스에 있는 구현 메서드**를 의미한다.

* 메서드 앞에 `default 예약어`가 붙는다.
* `구현부{}` 가 있어야 한다.



자바 8 Collection 인터페이스에 추가된 removeIf를 예로 들면 

```java
default boolean removeIf(Predicate<? super E> filter) {  
	Objects.requireNonNull(filter);  
	boolean removed = false;  
	final Iterator<E> each = iterator();  
	while (each.hasNext()) {  
		 if (filter.test(each.next())) {  
			 each.remove();  
			 removed = true;  
		 }  
	}  
	return removed;  
}
```

default라는 선언과 함께 기본 메서드를 작성할 수 있다.



RemoveIf 사용 예제

```java
List<String> list = new ArrayList<>();  
list.add("1");  
list.add("2");  
list.add("1");  
list.add("2");  
list.add("3");  
  
System.out.println("list.size() = " + list.size());   // 5
  
list.removeIf(number -> number.equals("1"));  
  
System.out.println("list.size() = " + list.size()); // 3
```



**장점**

- 기존 추상 메서드와 다르게 인터페이스 안에서 디폴트 구현을 지정할 수 있다.
- 디폴트 메서드를 재정의하지 않은 모든 클래스에서는 디폴트 구현을 사용하며, 재정의해 사용할 수도 있다.

**단점**

- 디폴트 메서드는 **구현 클래스에 대해 아무것도 모른 채 합의 없이 무작정 삽입될 뿐이므로 주의해야한다.**
- Java8에서는 람다를 제공하기 위해 핵심 컬렉션 인터페이스들에 다수의 디폴트 메서드들을 추가하였다.
  - 코드 품질이 높고 범용적이라 대부분의 상황에서 잘 작동한다.
  - 하지만 모든 상황을 커버할 수는 없다.







### 정리 - Default Method를 잘 사용하려면

1. 인터페이스를 구현할 때 세심한 주의를 기울여야한다.

Default Method로 기존 interface에 새로운 method를 추가하면 위험도 딸려온다.

2. 인터페이스를 릴리즈 한 후라도 결함을 수정하는게 가능한 경우도 있겠지만, 절대 그 가능성에 기대서는 안된다.

새로운 인터페이스라면 릴리즈 전에 반드시 테스트를 거쳐야하며, 다른 방식으로 최소한 3가지로 구현해봐야 한다.

각 인터페이스의 인스턴스를 다양한 작업에 활용하는 클라이언트도 여러개 만들어봐야한다.







### 지난주 발표(아이템 19) 보충 내용



`AbstractCollection class` 란 `skeletal implementation` 클래스라고 한다.





Vector를 예시로 들면 vector는 AbstractList를 extends하고있고, RandomAccess, Cloneable, Serializable을 implements하고있습니다.



Vector에서 제공하고있는 메서드들이 있는데 public으로 제공하는 내용은 외부에서 사용할 수 있도록 만들어졌고, protected는 내부적으로 기능을 구현하기 쉽도록 메서드를 만들어 사용합니다.





```java
public interface Collection<E>
extends Iterable<E>
The root interface in the collection hierarchy. A collection represents a group of objects, known as its elements. Some collections allow duplicate elements and others do not. Some are ordered and others unordered. The JDK does not provide any direct implementations of this interface: it provides implementations of more specific subinterfaces like Set and List. This interface is typically used to pass collections around and manipulate them where maximum generality is desired.
Bags or multisets (unordered collections that may contain duplicate elements) should implement this interface directly.

All general-purpose Collection implementation classes (which typically implement Collection indirectly through one of its subinterfaces) should provide two "standard" constructors: a void (no arguments) constructor, which creates an empty collection, and a constructor with a single argument of type Collection, which creates a new collection with the same elements as its argument. In effect, the latter constructor allows the user to copy any collection, producing an equivalent collection of the desired implementation type. There is no way to enforce this convention (as interfaces cannot contain constructors) but all of the general-purpose Collection implementations in the Java platform libraries comply.
```

https://docs.oracle.com/javase/7/docs/api/java/util/Collection.html



```java
public abstract class AbstractCollection<E>
extends Object
implements Collection<E>
This class provides a skeletal implementation of the Collection interface, to minimize the effort required to implement this interface.
To implement an unmodifiable collection, the programmer needs only to extend this class and provide implementations for the iterator and size methods. (The iterator returned by the iterator method must implement hasNext and next.)

To implement a modifiable collection, the programmer must additionally override this class's add method (which otherwise throws an UnsupportedOperationException), and the iterator returned by the iterator method must additionally implement its remove method.

The programmer should generally provide a void (no argument) and Collection constructor, as per the recommendation in the Collection interface specification.

The documentation for each non-abstract method in this class describes its implementation in detail. Each of these methods may be overridden if the collection being implemented admits a more efficient implementation.

This class is a member of the Java Collections Framework.
```

https://docs.oracle.com/javase/7/docs/api/java/util/AbstractCollection.html