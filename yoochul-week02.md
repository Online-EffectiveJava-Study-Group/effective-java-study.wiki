# 아이템 79. 과도한 동기화는 피하라
- 과도한 동기화는 `성능저하`, `교착상태`,  `예측할 수 없는 동작`의 원인이 된다.

## 외계인 메서드
- `응답 불가`와 `안전 실패`를 피하려면 `동기화 메서드`나 `동기화 블록` 안에서 제어를 절대로 클라이언트에 양도하면 안 된다
    - 안전 실패: 잘못된 결과를 계산해내는 오류
- 동기화 영역 바깥에서 온 메서드(외계인 메서드)는 통제할 수 없기 때문에 `예외`, `교착상태`, `데이터 훼손`을 일으킬 수 있다
    - 동기화된 영역 안에서 `재정의 할 수 있는 메서드 호출 금지`
    - 클라이언트가 넘겨준 `함수 객체 호출 금지`
    
- 다음은 어떤 집합(Set)을 감싼 `래퍼 클래스`이고, 이 클래스의 클라이언트는 <br />
집합에 원소가 추가되면 알림을 받을 수 있는  `관찰자 패턴`이다. [Gamma95]
    
```java
//코드 79-1 잘못된 코드, 동기화 블록 안에서 외계인 메서드를 호출한다.
public class ObservableSet<E> extends ForwardingSet<E>{
    public ObservableSet(Set<E> s) {
        super(s);
    }
    private final List<SetObserver<E>> observers = new ArrayList<>();

    public void addObserver(SetObserver<E> observer){
        synchronized (observers) {
            observers.add(observer);
        }
    }

    public boolean removeObserver(SetObserver<E> observer){
        synchronized (observers){
            return observers.remove(observer);
        }
    }

    private void notifyElementAdded(E element){
        synchronized(observers){
            for(SetObserver<E> observer : observers)
                observer.added(this, element);
        }
    }

    @Override public boolean add(E element){
        boolean added = super.add(element);
        if (added)
            notifyElementAdded(element);
        return added;
    }

    @Override public boolean addAll(Collection<? extends  E> c){
        boolean result = false;
        for(E element : c)
            result |= add(element); // notifyElementAdded를 호출된한다.
        return result;
    }
}
```
```java
// 코드 18-3 재사용할 수 있는 전달 클래스 (118쪽)
public class ForwardingSet<E> implements Set<E> {
    private final Set<E> s;
    public ForwardingSet(Set<E> s) { this.s = s; }

    public void clear()               { s.clear();            }
    public boolean contains(Object o) { return s.contains(o); }
    public boolean isEmpty()          { return s.isEmpty();   }
    public int size()                 { return s.size();      }
    public Iterator<E> iterator()     { return s.iterator();  }
    public boolean add(E e)           { return s.add(e);      }
    public boolean remove(Object o)   { return s.remove(o);   }
    public boolean containsAll(Collection<?> c)
    { return s.containsAll(c); }
    public boolean addAll(Collection<? extends E> c)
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
```java
// 집합 관찰자 콜백 인터페이스 (421쪽)
public interface SetObserver<E> {
    // ObservableSet에 원소가 더해지면 호출된다.
    void added(ObservableSet<E> set, E element);
}
```
- 눈으로 보기에 ObservalbleSet은 잘 동작할 것 같지만 아니다.

## 예측할 수 없는 동작

- 다음과 같은 0부터 99까지 출력하는 프로그램은 잘 동작한다.

```java
public static void main(String[] args){
    ObservableSet<Integer> set = new ObservableSet<>(new HashSet<>());
    
    set.addObserver((s, e) -> System.out.println(e));
    
    for (int i = 0; i <100; i++)
        set.add(i);
}
```

- 하지만 다음과 같이 `동기화 블록 안의 코드를 재정의`하면 문제가 발생한다. 
- 이 코드는 집합에 추가된 정숫값을 출력하다가, 값이 23이면 자기 자신을 제거한다.
    - 오류: 23까지 출력한 다음 [ConcurrentModificationException](https://www.baeldung.com/java-concurrentmodificationexception)을 던진다
    - 원인: 관찰자의 added 메서드 호출이 일어난 시점이, notifyElementAdded가 관찰자들의 리스트를 순회하는 도중이기 때문이다. <br />
    notifyElementAdded 메서드에서 수행하는 순회는 동기화 블록 안에 있어 동시 수정이 일어나지 않도록 보장하지만, <br />
    정작 자신이 콜백을 거쳐 되돌아와 수정하는 것까지는 막지 못한다

```java
    set.addObserver(new SetObserver<>(){
        public void added(ObservableSet<Integer> s, Integer e){
            System.out.println(e);
            if(e == 23)
                s.removeObserver(this);
        }
    });
```


## 교착상태

- 이번에는 구독해지를 하는 관찰자를 작성하는데, removeObserver를 직접 호출하지 않고 실행자 서비스(ExecutorService, 아이템80)를 사용해 다른 스레드한테 부탁한다
    - 오류: 이 프로그램을 실행하면 예외는 나지 않지만 `교착상태`에 빠진다
    - 원인:백그라운드스레드가 s.removeObserver를 호출하면 관찰자를 잠그려 시도하지만, <br />
    메인 스레드가 이미 락을 쥐고 있어(added()가 실행되는 notifyElementAdded()메서드에서 이미 메인 스레드가 락을 쥐므로 ) 락을 얻을 수 없다.<br />
    그와 동시에 메인 스레드는 백그라운드 스레드가 관찰자를 제거하기만 기다리는 상태에 빠진다.

```java
//코드79-2 쓸데없이 백그라운드 스레드를 사용하는 관찰자
set.addObserver(new SetObserver<Integer>() {
    @Override
    public void added(ObservableSet<Integer> s, Integer e) {
        System.out.println(e);
        if(e==23){
            ExecutorService exec = Executors.newSingleThreadExecutor();
            try{
                exec.submit(() -> s.removeObserver(this)).get();
            }catch (ExecutionException | InterruptedException ex){
                throw new AssertionError(ex);
            }finally{
                exec.shutdown();
            }
        }
    }
});
```

### 재진입 가능 락
- 똑같은 상황이지만 불변식이 임시로 깨진 경우,
자바 언어의 `락 재진입(reentrant)`을 허용하므로 교착상태에 빠지지는 않는다
    - 락 재진입 : 이미 락을 획득한 스레드는 같은 락을 얻기 위해 대기할 필요가 없음
- 첫 번째 예(예외발생)에서 외계인 메서드를 호출하는 스레드는 이미 락을 쥐고 있어, 다음번 락 획득도 성공한다. <br />
그 락이 보호하는 데이터에 대해 개념적으로 관련이 없는 다른 작업이 진행 중인데도 말이다. <br /> 
    - 원인: 락이 제 구실을 하지 못했기 때문
- `재진입 가능 락`은 객체 지향 멀티스레드 프로그램을 쉽게  구현할 수 있도록 해주지만, <br />
응답 불가(교착상태)가 될 상황을 `안전 실패(데이터 훼손)`로 변모시킬 수도 있다.


## 문제 해결
- 외계인 메서드 호출을 동기화 블록 바깥으로 옮기면 된다.
- notifyElementAdded 메서드에서 관찰자 리스트를 복사해 쓰면, 락 없이도 안전하게 순회할 수 있다.

```java
    private void notifyElementAdded(E element){
        List<SetObserver<E>> snapshot = null;
        synchronized(observers){
            snapshot = new ArrayList<>(observers);
        }
        for(SetObserver<E> observer : snapshot)
            observer.added(this,element);
    }
```
- 위 코드처럼 동기화 영역 바깥에서 호출되는 외계인 메서드를 `열린 호출(open call)`이라 한다.
- 열린 호출은 `실패 방지 효과`가 있고, `동시성 효율`을 크게 개선한다.
    - 이유: `외계인 메서드`가 얼마나 오래 실행될지 알 수 없는데, `동기화 영역 안`에서 호출되면  <br />
    그동안 `다른 스레드`는 보호된 자원을 사용하지 못하고 `대기`한다
    

## 문제 해결2
- `동시성 컬렉션 라이브러리`의 CopyOnWriteArrayLIst는 ArrayList를 구현한 클래스로, <br />
내부로 변경하는 작업은, 항상 깨끗한 복사본을 만들어 수행한다.
- 내부의 배열은 절대 수정되지 않으므로 순회할 때 락이 필요 없어 매우 `빠르다`
- CopyOnWirteArray는 `수정할 일이 드물고` `순회만 빈번히` 일어나는 관찰자 리스트 용도로 최적이다
    - 읽기 속도는 빠르지만, 쓰기 속도는 끔찍이 느리다
```java
private final List<SetObserver<E>> observers = new CopyOnWriteArrayList<>();

public void addObserver(SetObserver<E> observer){
    observers.add(observer);
}

public boolean removeObserver(SetObserver<E> observer){
    return observers.remove(observer);
}

private void notifyElementAdded(E element){
    for(SetObserver<E> observer : observers)
        observer.added(this, element);
}
```

- 위 코드에서 명시적으로 동기화한 곳이 사라졌다는 것에 주목하자

## 기본 규칙
- 동기화 영역에서는 가능한 일을 적게 하라
    - 락을 얻고, 공유 데이터를 검사하고, 필요하면 수정하고, 락을 놓는다
- `오래 걸리는 작업`은 아이템 78의 지침을 지키면서 `동기화 영역 바깥`으로 옮기는 방법을 찾자

## 성능
- 멀티코어가 일반화된 오늘날, 과도한 동기화가 초래하는 진짜 비용은 락을 얻는 데 드는 CPU 시간이 아니라, <br />
`경쟁`하느라 낭비하는 시간, 즉 병렬로 실행할 기회를 잃고, <br />
`모든 코어가 메모리를 일관되게 보기 위한 지연시간`이다. <br />
    - `가상머신의 코드 최적화를 제한`한다는 점도 과도한 동기화의 숨은 비용

## 가변 클래스
- 가변 클래스를 작성하려면, <br />
1. 동기화 없이, 그 클래스를 동시에 사용하는 클래스가 `외부에서 알아서 동기화`하게 하거나, <br />
2. `동기화를 내부에서 수행`해 스레드 안전한 클래스로 만들자(아이템 82)
    - 단, 클라이언트가 외부에서 객체 전체에 락을 거는 것보다 동시성을 월등히 개선할 수 있을 때만 사용
- java util은 (구식인 Vector, HashTable 제외) 첫 번째, java.util.concurrent는 두 번째 방식

### 자바 클래스 사례
- 자바 초창기에는 위 지침을 따르지 않는 클래스가 많았다 <br />

- StringBuffer 인스턴스는 거의 단일 스레드에서 쓰이지만, 내부적으로 동기화를 수행한다. <br />
이것이 `StringBuilder`가 등장한 이유이다. StringBuilder는 그저 동기화하지 않은 StringBuffer다.
<br />

- java.util.Random은 동기화하지 않는 버전인 `java.util.concurrent.ThreadLocalRandom`으로 대체되었다.
<br />

- 선택하기 어렵다면 동기화하지 말고, 문서에 `스레드 안전하지 않다`고 명시하자

## 클래스 내부 동기화
- 클래스 내부에서 동기화하려면, 락 분할(lock splitting), 락 스트라이핑(lock stripping), 
<br /> 비차단 동시성 제어(nonblocking concurrency control) 등 기법을 동원해 동시성을 높일 수 있다.


## 핵심 정리
- `교착상태`와 `데이터 훼손`을 피하려면 동기화 영역 안에서` 외계인 메서드` 호출 금지
- 동기화 영역 안의 `작업은 최소화`
- `가변 클래스`를 설계할 때는 스스토 동기화 할지 고민하기
- `멀티코어` 세상인 지금은 과도한 동기화를 피하는 게 과거 어느 때보다 중요
- 합당한 이유가 있을 때만 내부에서 동기화하고, 동기화 여부를 문서에 명화히 밝히자 (아이템 82)
