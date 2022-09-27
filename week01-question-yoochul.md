## 지난번 질문

InstrumentedSet의 addAll 을 호출하면, addAll 내에서 addCount 변수에 3번이 추가되고 add()도 3 번 호출이 되면서 addCount가 6이 되는 것이 아닌가? 

- 해답
  - 우리가 ForwardingSet에 HashSet을 합성으로 사용함으로, InstrumentedSet의 add()가 호출되는것이 아니라, HashSet의 add()가 호출된다. (즉, HashSet add()에는 addCount를 증가 시키는 로직이 없으므로 3번의 추가적인 증가는 없다)

```java
public class InstrumentedSet<E> extends ForwardingSet<E> {
    private int addCount = 0;

    public InstrumentedSet(Set<E> s) {
        super(s);
    }

    @Override
    public boolean add(E e) {
        addCount++;
        return super.add(e);
    }

    @Override
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }
  
    public int getAddCount() {
        return addCount;
    }

    public static void main(String[] args) {
        InstrumentedSet<String> s = new InstrumentedSet<>(new HashSet<>());
        s.addAll(Arrays.asList("넷", "다섯", "여섯"));
        System.out.println("this count is : " + s.getAddCount()); 
        System.out.println("toString : " + s.toString());
    }
}

// 결과
// this count is : 3
// toString : [넷, 여섯, 다섯]
```

```java
public class ForwardingSet<E> implements Set<E> {
    private final Set<E> s; // HashSet<String>
    public ForwardingSet(Set<E> s) { this.s = s; }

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

```java
public class HashSet<E> extends AbstractSet<E>
  implements Set<E>, Cloneable, java.io.Serializable
{
  //...
  public boolean add(E e) {
    return map.put(e, PRESENT)==null;
  }
  //...

}
```

```java
public abstract class AbstractSet<E> extends AbstractCollection<E> implements Set<E> {
	//...
}
```

```java
public abstract class AbstractCollection<E> implements Collection<E> {
  //...
  public boolean addAll(Collection<? extends E> c) {
    boolean modified = false;
    for (E e : c)
      if (add(e))
        modified = true;
    return modified;
  }
  //...
}
```

