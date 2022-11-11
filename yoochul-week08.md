# 아이템32. 제네릭과 가변인수를 함께 쓸 때는 신중하라

## 요약

- 가변인수(varargs)와 제네릭은 궁합이 좋지 않다. 
- 배열과 제네릭의 타입 규칙이 서로 다르기 때문이다.
  - 제너릭 varargs 사용시 배열의 참조를 노출하여 추상화가 완벽하지 못하다. 
  - [[JAVA 제네릭 배열을 생성하지 못하는 이유](https://pompitzz.github.io/blog/Java/whyCantCreateGenericsArray.html#%E1%84%8C%E1%85%A6%E1%84%82%E1%85%A6%E1%84%85%E1%85%B5%E1%86%A8%E1%84%80%E1%85%AA-%E1%84%87%E1%85%A2%E1%84%8B%E1%85%A7%E1%86%AF%E1%84%8B%E1%85%B4-%E1%84%8E%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%8C%E1%85%A5%E1%86%B7)](https://pompitzz.github.io/blog/Java/whyCantCreateGenericsArray.html#%E1%84%8C%E1%85%A6%E1%84%82%E1%85%A6%E1%84%85%E1%85%B5%E1%86%A8%E1%84%80%E1%85%AA-%E1%84%87%E1%85%A2%E1%84%8B%E1%85%A7%E1%86%AF%E1%84%8B%E1%85%B4-%E1%84%8E%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%8C%E1%85%A5%E1%86%B7)
- 그럼에도 제너릭 varargs 가 존재하는 이유는? 유용하기때문

## 타입 규칙의 차이: 배열 vs 제네릭

- 배열은 **공변** (부모타입으로 치환 가능) 이다. 
- 제네릭은 **불공변**이다.

```java
// 실행 중에 문제를 일으킴
Object[] objectArray = new Long[1];
objectArray[0] = "hello"; // ArrayStoreException 예외 발생

// 컴파일 되지 않는 코드
List<Object> ol = new ArrayList<Long>(); // 자료형 불일치
ol.add("hello");
```

제너릭 가변인수를 사용하게 될 경우 제네릭 타입의 근간인 타입 안전성을 위태롭게 할 수 있다.

```java
static void dangerous(List<String>... stringLists){
    List<Integer> intList = List.of(42);
    Object[] objects = stringLists;
    objects[0] = intList; // 힙 오염 발생
    String s = stringLists[0].get(0); // ClassCastException 
    // 마지막 줄에 컴파일러가 생성한 형변환이 숨어 있어, 오류가 발생한다.
}
```

이처럼 타입 안정성을 깨뜨리는데, 왜 제너릭 가변인수를 만들었을까??



다음 코드가 ClassCastException 이 나는 이유는 무엇일까?

이유 - 부모타입 Object[] 을 자식타입 String[] 으로 형변환이 불가하기에

```java
static <T> T[] toArray(T... args){
    return args;
}

//T 타입 인수 3개를 받아 그중 2개를 무작위로 골라 담은 배열을 반환
static <T> T[] pickTwo(T a, T b, T c){
    switch(ThreadLocalRandom.current().nextInt(3)){
        case 0: return toArray(a,b);
        case 1: return toArray(a,c);
        case 2: return toArray(b,c);
    }
    throw  new AssertionError(); //도달할 수 없다.
}

public static void main(String[] args){
    String[] attributes = pickTwo("좋은", "빠른","저련함");
}
```



## 가변인수 기능은 배열을 노출하여 추상화가 완벽하지 못하다

- 아래 예시는 배열의 참조를 노출하는 예시다.<br/>
  varargs 매개변수 배열을 그대로 반환하여, 힙 오염을 이 메서드를 호출한 쪽의 콜스택으로까지 전이하는 결과를 맞는다.<br/>
  toArray가 만드는 배열의 타입은 Object[]이다. <br/>
  pickTwo에 어떤 타입의 객체를 넘기더라도 담을 수 있는 가장 구체적인 타입이기 때문이다. <br/>
  따라서 main에서 attributes에 값이 저장될 때 컴파일러가 ClassCastException을 던진다.

```java
public class TypErrExam1 {
    static <T> T[] toArray(T... args){
        return args;
    }

    //T 타입 인수 3개를 받아 그중 2개를 무작위로 골라 담은 배열을 반환
    static <T> T[] pickTwo(T a, T b, T c){
        switch(ThreadLocalRandom.current().nextInt(3)){
            // toArray 로 보내질때 컴파일러가 자동으로 2개 인수를 Object[]로 감싸 보낸다.
                // toArray는 그대로 리턴하기에, 클라이언트에서 Object[] 를 받는다. 힙오염의 위험을 안겨준다?? 
            case 0: return toArray(a,b); 
            case 1: return toArray(a,c);
            case 2: return toArray(b,c);
        }
        throw  new AssertionError(); //도달할 수 없다.
    }

    public static void main(String[] args){
        String[] attributes = pickTwo("좋은", "빠른","저련함");
    }
}
```

## 그럼에도 제네릭 varargs 매개변수를 사용하는 이유

- 제네릭 varargs 매개변수는 타입 안전하지는 않지만, 실무에서 유용하기 때문에 허용된다. 
- 예시
  - `Arrays.asList(T... a)`
  - `Collections.addAll(Collections<? super T> c, T... elements)`
  - `EnumSet.of(E first, E... rest)`
- 제네릭 varargs 매개변수를 타입 안전하게 사용하는 방법은 존재한다. 
  메서드가 배열에 아무것도 저장하지 않고, 그 배열의 참조가 밖으로 노출되지 않으면 된다. 
  즉, varargs 매개변수 배열이 호출자로부터 그 메서드로 순수하게 인수들을 전달한는 일만 한다면 안전하다.

- 하지만 메서드 선언시, 실체화 불가 타입으로 varargs 매개변수를 선언하면 컴파일러가 경고를 보내는 문제도 있다.

- 제네릭 가변인수 메서드의 호출자 쪽에서 발생하는 경고는 @SafeVarargs 애너테이션을 메서드에 달아 제거할 수 있다.
  <br/> 자바 7 전에는 사용자가 이 경고들을 그냥 두거나 호출하는 곳마다 @SuppressWarnings("unchecked")
  <br/> 애너테이션을 달아 경고를 숨겨야 했다.

- 메서드에 제네릭 (혹은 매개변수화된) varargs 매개변수를 사용하고자 한다면,<br/>
  먼저 그 메서드가 타입 안전한지 확인한 다음 @SafaVarargs 애너테이션을 달아 사용하는 데 불편함을 없애야 한다.

- 아래 코드는  임의 개수의 매개변수를 인수로 받아, 받은 순서대로 그 안의 모든 원소를 <br/>
  하나의 리스트의 옮겨 담아 반환하는 것으로 문제를 해결한다.
  해당 메서드에 사용자를 헷갈리게 하는 컴파일 경고를 없애기 위해 @SafeVarargs를 달거나, <br/>
  varargs 매개변수를 List로 대체하자.

```java
//toArray 대체 솔루션1
@SafeVarargs
static <T> List<T> flatten(List<? extends T>... lists){
    List<T> result = new ArrayList<>();
    for (List<? extends T> list : lists)
        result.addAll(list);
    return result;
}

//toArray 대체 솔루션2
static <T> List<T> flatten(List<List<? extends T>> lists){
    List<T> result = new ArrayList<>();
    for (List<? extends T> list : lists)
        result.addAll(list);
    return result;
}
```