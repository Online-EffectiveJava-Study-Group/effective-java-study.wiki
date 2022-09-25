# 아이템 18: 상속보다는 컴포지션을 사용하라

상속은 코드를 재사용하는 강력한 수단이지만, 항상 최선은 아니다. 잘못 사용하면 오류를 내기 쉬운 소프트웨어를 만들게 된다.

상위 클래스가 어떻게 구현되느냐에 따라 하위 클래스의 동작에 이상이 생길 수 있다. 상위 클래스는 릴리스마다 내부 구현이 달라질 수 있으며, 그 여파로 코드 한 줄 건드리지 않은 하위 클래스가 오동작할 수 있다는 말이다.

## 상속과 컴포지션 차이는? 
is-a has-a

```java
class Engine {} // The Engine class.

class Automobile {} // Automobile class which is parent to Car class.

class Car extends Automobile { // Car is an Automobile, so Car class extends Automobile class.
  private Engine engine; // Car has an Engine so, Car class has an instance of Engine class as its member.
}
```

[상속의 위험성](http://redutan.github.io/2018/04/21/dangers-of-inheritance) <br />
[상속-구성 차이](https://stackoverflow.com/questions/2399544/difference-between-inheritance-and-composition)<br />
[참고](https://smjeon.dev/etc/composite-extends/) <br />
[전략 패턴](https://devfon.tistory.com/57)

## 책 잘못된 상속 예시

변형된 HashSet을 만들어 추가된 원소의 수를 저장하는 변수와 접근자 메서드를 추가했다. 그런 다음 HashSet에 원소를 추가하는 메서드인 add와 addAll을 재정의했다.

질문 - 3을 기대했지만 6이 나오는 이유는 무엇인가?

```java
// 잘못된 상속 예
public class InstrumentedHashSet<E> extends HashSet<E> {
   
    private int addCount = 0;

    public InstrumentedHashSet() {
    }

    public InstrumentedHashSet(int initCap, float loadFactor) {
        super(initCap, loadFactor);
    }

    @Override public boolean add(E e) {
        addCount++;
        return super.add(e);
    }

    @Override public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }

    public int getAddCount() {
        return addCount;
    }
    

    public static void main(String[] args) {
        InstrumentedHashSet<String> s = new InstrumentedHashSet<>();
        //자바 9 부터 지원하는 List.of로 리스트를 생성
        //그 전 버전 Arrays.asList 사용
        s.addAll(List.of("Snap", "Crackle", "Pop"));
        System.out.println(s.getAddCount());
    }
}
//--------------------------------------------------
Set<String> hashSet = new HashSet<>();
hashSet.add("hello1");
hashSet.add("hello2");
hashSet.add("hello3");
hashSet.add("hello4");

System.out.println(hashSet.size());
```
## 뭐가 문제였을까?
원인은 HashSet의 addAll 메서드가 add 메서드를 사용해 구현된데 있다.InstrumentedHashSet의 addAll은 addCount에 3을 더한 후 HashSet의 addAll 구현을 호출했다. HashSet의 addAll은 각 원소를 add 메서드를 호출해 추가하는데, 이때 불리는 add는 InstrumentedHashSet에서 재정의한 메서드다. 따라서 addCount에 값이 중복해서 더해져, 6이 나오게 된것이다.

## 상속을 계속 사용한 상태로 해결방법이 있다?
```java
@Override public boolean addAll(Collection<? extends E> c) {
    for (E e : c)
        add(e);
    return true;
}
```

## 하지만...
이런 방식으로 해결 가능하지만, 상위 클래스의 메서드 동작을 다시 구현하는 이 방식은 어렵고, 시간도 더 들고, 자칫 오류를 내거나 성능을 떨어뜨릴 수도 있다.

아까 stackoverflow에서 본 예제 int work 메서드 추가시 컴파일 불가 얘기.. <br />
책 내용->(하위 클래스가 깨지기 쉬운 이유는 더 있다. 다음 릴리스에서 **상위 클래스에 새로운 메서드를 추가**한다면 어떨까? 보안 때문에 컬렉션에 추가된 모든 원소가 특정 조건을 만족해야만 하는 프로그램을 생각해보자. 그 컬렉션을 상속하여 원소를 추가하는 모든 메서드를 재정의해 필요한 조건을 먼저 검사하게끔 하면 될 것 같다. 하지만 이 방식이 통하는 것은 상위 클래스에 또 다른 원소 추가 메서드가 만들어지기 전까지다. 다음 릴리스에서 우려한 일이 생기면 하위 클래스에서 재정의하지 못한 그 새로운 메서드를 사용해 '허용되지 않은' 원소를 추가할 수 있게 된다. 실제로도 컬렉션 프레임워크 이전부터 존재하던 Hashtable과 Vector를 컬렉션 프레임워크에 포함시키자 이와 관련한 보안 구멍들을 수정해야 하는 사태가 벌어졌다.
<br><br>
문제를 모두 피해 가는 묘안이 있다. 기존 클래스를 확장하는 대신, 새로운 클래스를 만들고 private 필드로 기존 클래스의 인스턴스를 참조하게 하자. 기존 클래스가 새로운 클래스의 구성요소로 쓰인다는 뜻에서 이러한 설계를 컴포지션(composition 구성)이라 한다. 새 클래스의 인스턴스 메서드들은 (private 필드로 참조하는) 기존 클래스의 대응하는 메서드를 호줄해 그 결과를 반환한다. 이 방식을 전달(forwarding)이라 하며 새 클래스의 메서드들을 전달 메서드(forwarding method)라 부른다. 이로써, 새로운 클래스는 기존 클래스의 내부 구현 방식의 영향에서 벗어난다.)

## InstrumentedHashSet을 컴포지션과 전달 방식으로 다시 구현한 코드. 
하나는 집합 클래스 자신이고, 다른 하나는 전달 메서드만으로 이뤄진 재사용 가능한 전달 클래스이다.

```java
// 래퍼 클래스 - 상속대신 컴포지션 사용 = 래퍼 클래스
public class InstrumentedSet<E> extends ForwardingSet<E> {
    private int addCount = 0;

    public InstrumentedSet(Set<E> s) {
        super(s);
    }

    @Override public boolean add(E e) {
        addCount++;
        return super.add(e);
    }
    @Override public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }
    public int getAddCount() {
        return addCount;
    }

     public static void main(String[] args) {
        InstrumentedSet<String> s = new InstrumentedSet<>(new TreeSet<>());
        s.add("하나");
        s.add("둘");
        s.add("셋");
        s.addAll(Arrays.asList("넷", "다섯", "여섯"));
        System.out.println("this count is : " + s.getAddCount());
        System.out.println("toString : " + s.toString());
    }
}
```

```java
// 재사용 가능한 전달 클래스 
public class ForwardingSet<E> implements Set<E> {
    private final Set<E> s; // Set의 구현체를 인스턴스로 참조하도록 private 필드를 정의
    public ForwardingSet(Set<E> s) { this.s = s; } // Set의 인스턴스를 인수로 받는 생성자

    // 전달하는 역할을 하는 메서드들
    public void clear()               { s.clear();            }
    public boolean contains(Object o) { return s.contains(o); }
    public boolean isEmpty()          { return s.isEmpty();   }
    public int size()                 { return s.size();      }
    public Iterator<E> iterator()     { return s.iterator();  }
    public boolean add(E e)           { return s.add(e);      } // add
    public boolean remove(Object o)   { return s.remove(o);   }
    public boolean containsAll(Collection<?> c)
                                   { return s.containsAll(c); }
    public boolean addAll(Collection<? extends E> c) // addAll
                                   { return s.addAll(c);      }
    public boolean removeAll(Collection<?> c)
                                   { return s.removeAll(c);   }
    public boolean retainAll(Collection<?> c)
                                   { return s.retainAll(c);   }
    public Object[] toArray()          { return s.toArray();  }
    public <T> T[] toArray(T[] a)      { return s.toArray(a); }
    @Override public boolean equals(Object o)
                                       { return s.equals(o);  }
    @Override public int hashCode()    { return s.hashCode(); }
    @Override public String toString() { return s.toString(); }
}
```

 이러한 구조는 기존 클래스에 새로운 기능을 덧씌운다는 뜻에서 **데코레이터 패턴**이라고 부릅니다.

## 데코레이터 패턴도 확인해보자. - 도형
[링크](https://www.tutorialspoint.com/design_pattern/decorator_pattern.htm)
가장 유명한 예쩨
```java
public interface Shape { //컴포넌트 - 실질적인 책임이 구현된 부분
    void draw();
}
//--------------------------------------------------------------
public class Circle implements Shape{ //용어적으로 Circle은 shape을 실체화한 반면 RedShapeDecorator는 일반화 하였다. 표현.
    @Override
    public void draw() {
        System.out.println("circle");
    }
}
//--------------------------------------------------------------
public class ShapeDecorator implements Shape{ //shape와 RedShapeDecorator를 동일시 해주는 역할
    Shape shape;

    public ShapeDecorator(Shape shape) {
        this.shape = shape;
    }

    @Override
    public void draw() {
        shape.draw();
    }
}
//--------------------------------------------------------------
public class RedShapeDecorator extends ShapeDecorator{ //실질적인 장식 인스턴스이며 추가된 책임의 주체부분
    public RedShapeDecorator(Shape shape) {
        super(shape);
    }

    private void setRedBorder(Shape decoratedShape){
        System.out.println("Border Color: Red");
    } 

   @Override
   public void draw() {
      shape.draw();	       
      setRedBorder(decoratedShape);
   }

    public static void main(String[] args) {
        Shape redShapeDecorator1 = new RedShapeDecorator(new Circle());
        Shape redShapeDecorator2 = new RedShapeDecorator(new Square());

        redShapeDecorator1.draw();
        redShapeDecorator2.draw();
    }
}
```
## 또다른 데코레이터 패턴 - 커피집

![사진](http://blog.lukaszewski.it/wp-content/uploads/2013/03/starbuzz-decorator.png)
![사진](http://blog.lukaszewski.it/wp-content/uploads/2013/03/class-explosion.png)
[커피 예제](https://medium.com/@mlbors/a-coffee-with-the-decorator-pattern-8e739b4724aa)

```java
abstract class BeverageBase {
    protected String description = "";

    public String getDescription() {
        return description;
    }
    public abstract double getCost();
}

class BlackTea extends BeverageBase {
    public BlackTea() {
        description = "Black tea from teabag";
    }
    @Override
    public double getCost() {
        return 5;
    }
}

class GreenTea extends BeverageBase {
    public GreenTea() {
        description = "Green leaf tea";
    }
    @Override
    public double getCost() {
        return 8;
    }
}

class Espresso extends BeverageBase {
    public Espresso() {
        description = "Small portion of strong coffee";
    }
    @Override
    public double getCost() {
        return 12;
    }
}
//--------------------------------------------------------------
abstract class CondimentsDecoratorBase extends BeverageBase {
}

class MilkCondiment extends CondimentsDecoratorBase {
    private BeverageBase beverage;

    public MilkCondiment(BeverageBase beverage) {
        this.beverage = beverage;
        description = this.beverage.getDescription() + " + Milk";
    }
    @Override
    public double getCost() {
        return beverage.getCost() + 3;
    }
}

class ChocolateCondiment extends CondimentsDecoratorBase {
    private BeverageBase beverage;

    public ChocolateCondiment(BeverageBase beverage) {
        this.beverage = beverage;
        description = this.beverage.getDescription() + " + Chocolate";
    }
    @Override
    public double getCost() {
        return beverage.getCost() + 4;
    }
}

class SugarCondiment extends CondimentsDecoratorBase {
    private BeverageBase beverage;

    public SugarCondiment(BeverageBase beverage) {
        this.beverage = beverage;
        description = beverage.getDescription() + " + Sugar";
    }
    @Override
    public double getCost() {
        return beverage.getCost() + 1;
    }
}
//--------------------------------------------------------------
public class Program {

    static void printBeverage(BeverageBase beverage) { //주문한 상품 설명, 가격 출력
        System.out.println("Beverage: " + beverage.getDescription()
                + ", Cost: " + beverage.getCost());
    }

    public static void main(String args[]) throws Exception {
        BeverageBase espresso = new Espresso();
        BeverageBase blackTea = new BlackTea();
        BeverageBase greenTea = new GreenTea();

        printBeverage(espresso);
        printBeverage(blackTea);
        printBeverage(greenTea);

        System.out.println("========================");
        BeverageBase capuccino = new SugarCondiment(new MilkCondiment(new Espresso()));
        printBeverage(capuccino);

        BeverageBase greenTeaWithSugar = new SugarCondiment(new GreenTea());
        printBeverage(greenTeaWithSugar);

    }
}
```
## 다시 InstrumentedSet으로 돌아와서..
InstrumentedSet은 HashSet의 모든 기능을 정의한 Set 인터페이스를 활용해 설계되어 견고하고 아주 유연하다. 임의의 Set에 계측 기능을 (instrumentation) 덧씌워 새로운 Set으로 만드는 것이 이 클래스의 핵심이다.

**상속 방식은** 구체 클래스 각각을 따로 확장해야 하며, 지원하고 싶은 상위 클래스의 생성자 각각에 대응하는 생성자를 별도로 정의해줘야 한다. **하지만** 지금 선보인 **컴포지션 방식은** 한 번만 구현해두면 어떠한 Set 구현체라도 계측할 수 있으며, 기존 생성자들과도 함께 사용할 수 있다. 

```java
Set<Instant> times = new InstrumentedSet<>(new TreeSet<>(cmp));
Set<E> s = new InstrumentedSet<>(new HashSet<>(INIT_CAPACITY));
//--------------------------------------------------------------
static void walk(Set<Dog> dogs) {
    InstrumentedSet<Dog> iDogs = new InstrumentedSet<>(dogs);
    ... // Within this method use iDogs instead of dogs
}
```

다른 Set 인스턴스를 감싸고(wrap) 있다는 뜻에서 InstrumentedSet 같은 클래스를 **래퍼 클래스**라 하며, 다른 Set에 계측 기능을 덧씌운다는 뜻에서 **데코레이터 패턴**(Decorator pattern)이라고 한다. 


> 핵심정리
>
> 상속은 강력하지만 **캡슐화를 해친다**는 문제가 있다. **상속은** 상위 클래스와 하위 클래스 순수한 **is-a 관계일 때만 써야 한다.** is-a 관계일 때도 안심할 수만은 없는게, 하위 클래스의 패키지가 상위 클래스와 다르고, 상위 클래스가 확장을 고려해 설계되지 않았다면 여전히 문제가 될 수 있다. 상속의 취약점을 피하려면 상속 대신 **컴포지션과 전달을 사용하자.** 특히 래퍼 클래스로 구현할 적당한 인터페이스가 있다면 더욱 그렇다. 래퍼 클래스는 하위 클래스보다 견고하고 강력하다.