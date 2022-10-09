# 아이템 50. 적시에 방어적 복사본을 만들라

- 신뢰할 수 없는 클라이언트와는 복사본을 주고받는다.



## 안티패턴 : 레퍼런스 변수로 객체 내부 데이터를 변경

- 레퍼런스 변수를 불변으로 만들었지만, 할당된 객체 내부를 변경한 경우

```
//아래와 같이 private final 멤버를 선언한 클래스라도
class Period {
		private final Date p;
		Period (Date p){
				this.p = p;
		}
}

//이런 방식으로 불변식이 깨질 수 있다
Date d = new Date();
Period period = new Period(d);
d.setYear(78);
```



## 바른패턴 : 불변 클래스 또는 방어적 복사를 활용

- 객체 내부를 변경할 수 없는 클래스를 사용한다. Date의 경우 `Instant`, `LocalDateTime`, `ZonedDateTime`로 대체할 수 있다.

- 객체를 방어적으로 복사한다.
  - **SETTER**
    - 유효성 검사는 복사/할당후에 수행한다. 멀티스레딩 환경에서는 검사/사용시점 사이에 원본 객체가 변경될 수 있기 때문이다(`검사시점/사용시점(time-of-check/time-of-use) 공격(TOCTOU)`.)
    - 방어적 복사에 `clone` 메서드도 사용하지 않았다. Date 클래스는 final이 아니므로, Date를 확장해 clone이 재정의된 클래스 객체를 전달했을 수 있다.
  - **GETTER**
    - 레퍼런스를 이용해 객체 내부를 변경할 수 있다. 복사본을 전달하자.
    - 이때는 `clone` 메서드를 사용해도 무방하다. Date 클래스라는게 확실하기 때문이다.

```
class Period {
		private final Date p;
  
		Period (Date p){
      //데이터를 복사해서 할당한다
			this.p = new Date(p.getTime());
      //복사 후 유효성을 검사한다
      if(!isValidDate(this.p){
        throw new IllegalArgumentException("Invalid Date");
      }
		}
         
    public Date getP() {
      return new Date(p.getTime());
    }
}
```

- 방어적 복사를 생략해도 되는 경우
  - 해당 클래스와 클라이언트가 상호 신뢰할 수 있을 때
  - 불변식이 깨지더라도 그 영향이 호출한 클라이언트로 국한될때



## 그리고 몇가지 더

- **final** : 변수나 메서드 또는 클래스가 변경불가능하도록 바뀐다. 
  - 다시말해 원시변수는 상수가 된다.
  - ==참조변수는 다른 객체를 가리킬 수 없다.==
  - 메서드는 오버라이드 할 수 없다.
  - 클래스는 상속할 수 없다.
- **아이템13 - clone 재정의는 주의해서 진행**
  - clone 메서드가 구현된 A 클래스를 상속해 B 클래스를 만들었다.
    - 생성자, 팩토리 메서드를 타지 않고 객체가 생성된다. 꼭 필요한 필드가 초기화되지 않았을 수 있다.
    - super.clone도 호출될텐데 원하는 결과와 다를 수 있다.
    - 원본과 복제 객체의 필드가 같은 레퍼런스를 참조하면 오류가 발생할 수 있다.
    - A.clone이 구현되지 않았다면 CloneNotSupportedException이 발생한다.
  - 상위 클래스의 clone 로직을 정확히 이해하고, 그리고 새로 구현하는 clone에 생성자/팩토리 메서드의 객체 생성 로직을 잘 담아낼 게 아니라면
  - ==객체를 인자로 받아 복사본 객체를 반환하는 생성자/팩토리 메서드를 오버로딩해두는 편이 낫다.==

- **불변 래퍼 클래스** : 아래와 같은 코드를 실행하면 그 결과값은?

```
public class Main {
    public static void main(String[] args) {
        String s = "hello";
        changeString(s);
        System.out.println(s);
    }
    public static void changeString(String param) {
        param += " world";
    }
}
```

<details>
  <summary>정답은?</summary>
  "hello"
</details>

<details>
  <summary>그 이유는?</summary>
  <ul>
    <li> `changeString()`을 호출하며 전달된 `String param`은 레퍼런스 변수로 스택영역에 생성되며, 힙영역에 생성된 문자열 데이터 "hello"를 가리키고 있다.</li>
    <li>`Integer, Character, Byte, Boolean, Long, Double, Float, Short`와 같은 Immutable Wrapper Class의 경우 내부에 실제 값을 저장하는 `value`멤버가 있는데 `private final`로 선언되어 생성자에 의해 생성되는 순간에만 초기화되고 변경불가능한 값으로 규정되어 있다.</li>
    <li>이에 따라 `changeString()` 메소드에서 `param`은 "hello world"라는 새로운 문자열을 힙영역에 생성하고 참조한다.</li>
    <li>또한 `param`은 스택 영역에 생성되었으므로 `changeString()` 메소드가 종료됨에 따라 스택에서 해제되고 "hello world" 문자열은 가비지콜렉터에 의해 메모리가 해제된다.</li>
    <li>결론적으로 `main()`의 `s`는 여전히 힙 영역 내 "hello"를 가리키게 된다.</li>
  </ul>
</details>


