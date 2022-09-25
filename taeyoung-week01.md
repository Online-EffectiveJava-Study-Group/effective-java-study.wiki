# 아이템 5. 자원을 직접 명시하지 말고 의존 객체 주입을 사용하라

- 이른바 '의존성 주입', 생성 시점에 필요한 객체를 주입받는다.
- 서플라이어를 전달받아(`()->Something`) 동적으로 생성한다.



## 안티패턴 : 정적 유틸리티, 싱글턴을 잘못 사용한 사례

- 사전을 참조하는 맞춤법 검사기
  - 언어별로 업무별로 다양한 사전을 참조해야 한다
  - 정적 유틸리티 또는 싱글턴 클래스는 유연하게 대응하기 어렵다 :thumbsdown:
    - 정적 유틸리티 : 생성자를 private으로 감추고, 정적 멤버를 정적 메서드로 조회
    - 싱글턴 : 생성자를 private으로 감추고, 객체를 클래스 내부 정적 멤버로 생성/조회 
  - 둘 다 사전을 하나만 사용한다고 가정하기 때문에
  - 게다가 테스트용 사전이 필요하다면?

  

- 클라이언트 코드

```java
SpellChecker spellChecker = new SpellChecker(); //언제나 같은 사전을 사용함
spellChecker.isValid("마춤뻡");
```

- 코드 5-1 정적 유틸리티 사례

```java
public class SpellChecker {
    private static final Lexicon dictionary = ...;

    private SpellChecker() {}

    public static boolean isValid(String word) { ... }
    public static List<String> suggestions (String typo) { ... }
}
```

- 코드 5-2 싱글턴 사례

```java
public class SpellChecker {
    private final Lexicon dictionary = ...;

    private SpellChecker() {}
    public static SpellChecker INSTANCE = new SpellChecker(...);
  
    public boolean isValid(String word) { ... }
    public List<String> suggestions (String typo) { ... }
}
```



## 바른패턴 : 의존 객체 주입을 사용

- 의존객체주입
  - 인스턴스를 생성할 때, 생성자에 필요한 자원을 넘겨주는 방식 :thumbsup:
  - 의존성이 수 천개나 되는 큰 프로젝트에서는 복잡도를 높인다 (그리고 순환참조 문제...)



- 의존성주입

```java
public class SpellChecker {

    private final Lexicon dictionary; //final로 불변을 보장하자

    public SpellChecker(Lexicon dictionary) { //생성자에 필요한 자원을 넘겨준다
        this.dictionary = Objects.requireNonNull(dictionary);
    }
    
    public boolean isValid(String word) {...}
    public List<String> suggestions(String typo) {...}
}
```

```java
//클라이언트
Lexicon lexicon = ...; //Lexicon객체 생성
SpellChecker spellChecker = new SpellChecker(lexicon); //주입
spellChecker.isValid("마춤뻡"); //false
```

  

- 싱글턴 + 정적 팩토리를 활용한 의존성주입

```java
public class SpellChecker {
    private final Lexicon dictionary = ...;

    private SpellChecker() {}
  
 		// null로 초기화, 필요할때 옵션에 따라 새로 만들어서 반환
    public static SpellChecker INSTANCE = null;
  	public static SpellChecker getINSTANCE(String option){
      if(INSTANCE == null){
        INSTANCE = new SpellChecker(option);
        return INSTANCE;
      }
      return INSTANCE;
    }
  
    public boolean isValid(String word) { ... }
    public List<String> suggestions (String typo) { ... }
}
```

```java
//클라이언트
Lexicon lexicon = SpellChekcer.getINSTANCE(kr) //Lexicon객체 생성
SpellChecker spellChecker = new SpellChecker(lexicon); //주입
spellChecker.isValid("마춤뻡"); //false
```

  

- 빌더를 활용한 의존성주입

```java
//클라이언트
SpellChecker spellChecker = SpellChecker.locale(kr).domain(java).build();
spellChecker.isValid("마춤뻡"); //false
```

  

- 팩터리/Supplier를 넘겨 의존성주입
  - 한정적 와일드카드를 사용해 팩터리 타입 매개변수를 제한
  - `SpellChecker(Supplier<? extends Foo> supplier)`
    - **Supplier** : 람다를 메서드 매개변수로 받기 위한 인터페이스의 한 종류이다. 이러한 인터페이스를 '함수형 인터페이스'라고 부르는데 추상 메서드가 반드시 하나여야 한다. 람다는 함수형 인터페이스의 구현체로 취급되어 자바에서도 함수를 '일급객체', 다시 말해 메서드의 매개변수로 전달할 수 있다.
    - **한정적 와일드카드** : `<? extends Foo>`, `<? super Foo>`
    - **비한정적 와일드카드** : `<?>`

```java
//클라이언트
SpellChecker spellChecker = new  SpellChecker(()->{
  //Lexicon을 생성하는 코드
  //return lexicon
});
spellChecker.isValid("마춤뻡"); //false
```



## one more thing

- 자바빈 등록/사용시 주의할점 
  - 한 곳에서만 필요한 객체라면 빈으로 등록해 사용하지 말자.
  - 공유되는 자원인데, 언제/어떻게 생성됐는지도 모른다.

- 스프링에서 의존성 주입하기

  - 참조 : [book-effective-java/5_자원을_직접_명시하지_말고_의존 객체_주입을_사용하라_안송이.md at main · Meet-Coder-Study/book-effective-java (github.com)](https://github.com/Meet-Coder-Study/book-effective-java/blob/main/2장/5_자원을_직접_명시하지_말고_의존 객체_주입을_사용하라_안송이.md)

  - 의존성주입 적용전/후

    ```java
    @Service
    public class ShopService{
        public void findAllShop(){
    			ShopRepository shopRepository = new FoodShop(); //고정
    			shopRepository.findAll(); 
    		}
    }
    ```

    ```java
    @Service
    public class ShopService{
    		private ShopRepository shopRepository;
        public ShopService(ShopRepository shopRepository){ //생성시점에 주입
    			this.shopRepository = shopRepository;
    		}
    		public void findAllShop(){
    			shopRepository.findAll();
    		}
    }
    ```

  - 테스트코드

    ```java
    @Test
    public class testFindAll(){
    		ShopRepository foodShop = new FoodShop();
    		ShopService shopService = new ShopService(foodShop);
    		shopService.findAll();
    }
    ```

  - 의존성주입 방법

    ```java
    //생성자
    @Service
    public class ShopService{
    		private ShopRepository shopRepository;
        public ShopService(ShopRepository shopRepository){
    			this.shopRepository = shopRepository;
    		}
    }
    
    //필드
    @Service
    public class ShopService{
    		@Autowired
    		private ShopRepository shopRepository;
    }
    
    //setter
    @Service
    public class ShopService{
    		private ShopRepository shopRepository;
    		@Autowired
    		public ShopService(ShopRepository shopRepository){
    			this.shopRepository = shopRepository;
    		}
    }
    ```

- 스프링 의존성주입 방법별 장단점 (참조: 김영한님 JPA강의)

  - 생성자 의존성 주입
    - 장점
      - ==**필수적으로 사용해야 하는 레퍼런스 없이는 인스턴스를 만들지 못하도록 강제함**==
      - Spring 4.3 이상부터는 생성자가 하나인 경우 @Autowired를 사용하지 않아도 됨
      - Circular Dependency / 순환 참조 의존성을 알아 차릴 수 있음
      - 생성자에 점차 많은 의존성이 추가 될 경우 리팩토링 시점을 감지 할 수 있음
      - **의존성 주입 대상 필드를 final로 불편 객체 선언할 수 있음**
      - **테스트 코드 작성시 생성자를 통해 의존성 주입이 용이함**
    - 단점
      - ==어쩔 수 없는 순환 참조는 생성자 주입으로 해결하기 어려움==
        - 이러한 경우에는 나머지 주입 방법 중에 하나를 사용
        - 가급적이면 순환 참조가 발생하지 않도록 하는 것이 더 중요
  - 필드 의존성 주입
    - 장점
      - 간단하다!
    - 단점
      - ==의존 관계가 눈에 잘 보이지 않아 추상적이고==, 이로 인해 의존성 관계가 과도하게 복잡해질 수 있음
        - 반대로 Constructor injection과 Setter injection은 의존성을 명확하게 커뮤니케이션 함
      - 이는 SRP / 단일 책임 원칙에 반하는 안티패턴
      - DI Container와 강한 결합을 가져 외부 사용이 용이하지 않음
        - ==단위 테스트시 의존성 주입이 용이하지 않음==
      - 의존성 주입 대상 필드가 **final 선언 불가**
  - Setter 의존성 주입
    - 장점
      - 의존성이 선택적으로 필요한 경우에 사용
      - 생성자에 모든 의존성을 기술하면 과도하게 복잡해질 수 있는 것을 선택적으로 나눠 주입 할 수 있게 부담을 덜어줌
      - 생성자 주입 방법과 Setter 주입 방법을 적절하게 상황에 맞게 분배하여 사용
    - 단점
      - **의존성 주입 대상 필드가 final 선언 불가**