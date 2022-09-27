## 지난번 질문

InstrumentedSet의 addAll 을 호출하면, addAll 내에서 addCount 변수에 3번이 추가되고 add도 3 번 호출하는 것이 아닌가? 

- 답
  - 우리가 ForwardingSet을 이용함으로, InstrumentedSet의 add()가 호출되는것이 아니라, HashSet의 add()가 호출된다. (즉, HashSet add()에는 addCount를 증가 시키는 로직이 없으므로 잘 3번으로 출력되게 된다.)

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









