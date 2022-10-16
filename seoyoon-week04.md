## 아이템 19. 상속을 고려해 설계하고 문서화하라. 그러지 않았다면상속을 금지하라



### 상속용 클래스가 지켜야할 규약

#### 1. 상속을 고려하여 문서화하라

* 내부 메커니즘을 문서화하라

  재정의가 가능한 메서드들을 내부적으로 어떻게 이용하는지 문서로 남겨야 한다. 

* 작성해야 하는 내용

  문서에는 호출하는 메서드의 내용과 호출 순서

  호출 결과가 이어지는 처리에 주는 영향

* '재정의 가능' 이란 public과 protected 메서드 중 final이 아닌 모든 메서드를 뜻한다.

#### Implementation Requirements

API 문서의 메서드 설명 끝에서 종종 “Implementation Requirements”로 시작하는 절을 볼 수 있는데, 그 메서드의 내부 동작 방식을 설명하는 곳이다. 이 절은 메서드 주석에 @implSpec 태그를 붙여주면 자바독 도구가 생성해준다.

예시로, java.util.Abstraction의 remove 메서드 문서를 보자.

- **Implementation Requirements:** 이 메서드는 컬렉션을 순회하며 주어진 원소를 찾도록 구현되었다. 주어진 원소를 찾으면 반복자의 remove 메서드를 사용해 컬렉션에서 제거한다. 이 컬렉션이 주어진 객체를 갖고 있으나, 이 컬렉션의 iterator 메서드가 반환한 반복자가 remove 메서드를 구현하지 않았다면 UnsupportedOperationException을 던지니 주의하자.

[https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/AbstractCollection.html#remove(java.lang.Object)](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/AbstractCollection.html#remove(java.lang.Object))

```
/**
 * {@inheritDoc}
 *
 *@implSpec
* This implementation iterates over the collection looking for the
 * specified element.  If it finds the element, it removes the element
 * from the collection using the iterator's remove method.
 *
 *<p>Note that this implementation throws an
 * {@codeUnsupportedOperationException} if the iterator returned by this
 * collection's iterator method does not implement the {@coderemove}
 * method and this collection contains the specified object.
 *
 *@throwsUnsupportedOperationException {@inheritDoc}
 *@throwsClassCastException            {@inheritDoc}
 *@throwsNullPointerException          {@inheritDoc}
 */
public boolean remove(Object o) {
    // ...
}
```

이 설명에 따르면 iterator 메서드를 재정의하면 remove 메서드의 동작에 영향을 줌을 확실히 알 수 있다. iterator 메서드로 얻은 반복자의 동작이 remove 메서드의 동작에 주는 영향도 정확히 설명했다.



#### 2. 클래스의 내부 동작 과정 중간에 끼어들 수 있는 훅 메서드를 선별하여 protected메서드 형태로 공개해야 할 수도 있다.

내부 매커니즘을 문서로 남기는 것만이 상속 설계의 전부는 아니다. 효율적인 하위 클래스를 큰 어려움 없이 만들 수 있게 하려면 클래스의 내부 동작 과정 중 끼어들 수 있는 훅(hook)을 잘 선별하여 protected 메서드 형태로 공개해야 할 수도 있다.

 

java.util.AbstractList의 removeRange 메서드를 예로 살펴보자.

- **Implementation Requirements:** 이 메서드는 fromIndex에서 시작하는 리스트 반복자를 얻어 모든 원소를 제거할 때까지 ListIterator.next와 ListIterator.remove를 반복 호출하도록 구현되었다. **주의: ListIterator.remove가 선형 시간이 걸리면 이 구현의 성능은 제곱에 반비례한다.**

[https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/AbstractList.html#removeRange(int,int)](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/AbstractList.html#removeRange(int,int))

```
/**
 * Removes from this list all of the elements whose index is between
 * {@codefromIndex}, inclusive, and {@codetoIndex}, exclusive.
 * Shifts any succeeding elements to the left (reduces their index).
 * This call shortens the list by {@code(toIndex - fromIndex)} elements.
 * (If {@codetoIndex==fromIndex}, this operation has no effect.)
 *
 *<p>This method is called by the {@codeclear} operation on this list
 * and its subLists.  Overriding this method to take advantage of
 * the internals of the list implementation can<i>substantially</i>
* improve the performance of the {@codeclear} operation on this list
 * and its subLists.
 *
 *@implSpec
* This implementation gets a list iterator positioned before
 * {@codefromIndex}, and repeatedly calls {@codeListIterator.next}
 * followed by {@codeListIterator.remove} until the entire range has
 * been removed.<b>Note: if {@codeListIterator.remove} requires linear
 * time, this implementation requires quadratic time.</b>
*
 *@paramfromIndexindex of first element to be removed
 *@paramtoIndexindex after last element to be removed
 */
protected void removeRange(int fromIndex, int toIndex) {
    ListIterator<E> it = listIterator(fromIndex);
    for (int i=0, n=toIndex-fromIndex; i<n; i++) {
        it.next();
        it.remove();
    }
}
```

이 메서드는 단지 clear 메서드를 고성능으로 만들기 위해서 구현됐다. 만약 removeRange 메서드가 없다면 하위 클래스에서 clear 메서드를 호출하면 (제거할 원소 수의) 제곱에 비례해 성능이 느려지거나 새로 구현해야 했을 것이다.

 

##### **어떤 메서드를 protected로 노출해야 할까?**

상속용 클래스를 설계할 때 어떤 메서드를 protected로 노출해야 할지 어떻게 결정할까? 최선의 방법은 잘 예측해본 다음 실제로 하위 클래스를 하나 만들어 테스트를 해보는 것이다. protected 메서드는 하나하나가 내부의 구현이므로 그 수는 가능한 적어야 한다. 한편으로는 너무 적게 노출해서 상속으로 얻는 이점마저 없애지 않도록 주의해야 한다.





#### 3. 상속용 클래스의 생성자는 재정의 가능 메서드를 호출해서는 안된다.

* 프로그램이 오동작 할 수 있다.
* 상위 클래스의 생성자가 하위 클래스의 생성자보다 먼저 실행되므로, 하위 클래스에서 재정의한 메서드가 하위 클래스의 생성자보다 우선적으로 호출된다.
* private, final, static 메서드는 재정의가 불가능하니 생성자에서 호출해도 문제 없다.



예시

```
// Super.java
public class Super {

    public Super() {
        // 잘못된 예시!!
        overrideMe();
    }

    public void overrideMe(){

    }
}


// Sub.java
public class Sub extends Super{

    private final Instant instant;

    public Sub() {
        super();
        instant = Instant.now();
    }

    @Override
    public void overrideMe() {
        System.out.println(instant);
    }

    public static void main(String[] args) {
        Sub sub = new Sub();
        sub.overrideMe();
    }
}
```



instant를 두번출력하지 않고 첫번째는 null을 출력한다. 상위 클래스의 생성자가 인스턴스 필드를 초기화 하기도 전에 먼저 overrideme를 호출하기 때문이다.



#### 4. Cloneable, Serializable 인터페이스를 주의하자

둘 중 하나라도 구현한 클래스를 상속할 수 있게 설계하는 것은 좋지 않은 방법이다.

clone과 readObject 메서드는 생성자와 비슷한 효과를 낸다. 즉 clone과 readObject 모두 직접적으로 또는 간접적으로 재정의 가능 메서드를 호출해서는 안된다.

- readObject의 경우 하위 클래스의 상태가 미처 다 역직렬화되기 전에 재정의한 메서드부터 호출하게 된다.
- clone의 경우 하위 클래스의 clone 메서드가 복제본의 상태를 (올바른 상태로) 수정하기 전에 재정의한 메서드를 호출한다. 특히 clone은 원본 객체에도 피해를 줄 수 있다.





### 상속을 고려하지 않고 설계된 클래스는 절대 상속해서는 안된다. 

일반적인 구체 클래스는 final도 아니고 상속용으로 설계되거나 문서화되지도 않았다. 하지만 그대로 두면 위험하다. 변화가 생길 때마다 하위 클래스를 오동작하게 만들 수 있기 때문이다. 실제로 보통 구체 클래스 내부만 수정했음에도 이를 확장한 클래스에서 문제가 생겼다는 버그 리포트가 드물지 않게 발생한다.

 

따라서 상속용으로 설계하지 않은 클래스는 상속을 금지해야 한다. 상속을 금지하는 방법은 두 가지다.

1. 클래스를 final로 선언하기
2. 모든 생성자를 private이나 package-private으로 선언하고 public 정적 팩토리 만들기

 

구체 클래스가 표준 인터페이스를 구현하지 않았는데 상속을 금지하면 사용하기에 상당히 불편해진다. 이런 클래스라도 상속을 꼭 허용해야겠다면 합당한 방법이 하나 있다.

- 클래스 내부에서는 재정의 가능 메서드를 사용하지 않게 만들고 이 사실을 문서로 남기는 것이다.



### 정리

상속용 클래스를 설계하기란 결코 만만치 않다.

1. 클래스 내부에서 스스로를 어떻게 사용하는지(자기사용 패턴) 모두 문서로 남겨야 하며, 일단 문서화한 것은 그 클래스가 쓰이는 한 반드시 지켜야 한다. 그러지 않으면 그 내부 구현 방식을 믿고 활용하던 하위 클래스를 오동작하게 만들 수 있다.
2. 다른 이가 효율 좋은 하위 클래스를 만들 수 있도록 일부 메서드를 protected로 제공해야 할 수도 있다.

 

그러니 클래스를 확장해야 할 명확한 이유가 떠오르지 않으면 상속을 금지하는 편이 좋다. 상속을 금지하려면 클래스를 final로 선언하거나 생성자 모두를 외부에서 접근할 수 없도록 만들면 된다.

