# 아이템2. 생성자에 매개변수가 많다면 빌더를 고려하라

정적팩토리메소드와 생성자의 제약 중 하나는 매개변수가 많을때 적절하게 대응하기가 어렵다는 것이다.

## 1. 점층적 생성자 패턴
- 필수 매개변수만 받는 생성자 외에 선택 매개변수를 포함하는 생성자들을 점층적으로 늘려가는 방식

ex) 음식의 영양소 정보를 포함하는 클래스
```java
public class Nutrient {
    private int carbohydrate; //필수
    private int protein;      //필수
    private int fat;          //선택
    private int calories;     //선택

    public Nutrient(int carbohydrate, int protein){
        this(carbohydrate, protein, 0);
    }

    public Nutrient(int carbohydrate, int protein, int fat) {
        this(carbohydrate,protein,fat, 0);
    }

    public Nutrient(int carbohydrate, int protein, int fat, int calories) {
        this.carbohydrate = carbohydrate;
        this.protein = protein;
        this.fat = fat;
        this.calories = calories;
    }
}
```
- 매개변수가 많을 때, 주로 사용하던 방식으로 원하는 매개변수를 포함한 가장 짧은 생성자를 호출해주면 됨.

* 단점
- 매개변수가 많아질수록 생성자의 수가 많아져 코드 효율 및 가독성이 저하됨.
- 매개변수들의 의미가 무엇인지 찾기 위해 생성자를 확인해야 함.
- 파라미터에 넘겨주는 값의 순서가 바뀌더라도 타입이 동일하다면 컴파일러가 알아낼 수 없으므로 오류를 찾기 쉽지 않음.
- 필요없는 매개변수가 있더라도, 적절한 생성자가 없을 경우에 값을 지정해서 사용해야 함.
    ex) Nutrient rice = new Nutrient(150, 50, 0, 180);
       -> 지방이라는 매개변수는 필수값이 아니지만 적절한 생성자가 없기 때문에 지방(fat) 파라미터에 0을 넘겨주어 사용

## 2. 자바빈즈 패턴
- 매개변수가 없는 생성자로 객체를 만든 후, setter 메소드를 호출하여 원하는 매개변수 값을 설정하는 방식

ex) 음식의 영양소 정보를 포함하는 클래스
```java
public class Nutrient2 {
    private int calories;
    private int carbohydrate;
    private int fat;
    private int protein;

    public Nutrient2() {};

    public void setCalories(int val) { calories = val; }
    public void setCarbohydrate(int val) { carbohydrate = val; }
    public void setFat(int val) { fat = val; }
    public void setProtein(int val) { protein = val; }
}
```
```java
public class Rice {
    public static void main(String args[]) {
        Nutrient2 rice = new Nutrient2();

        rice.setCarbohydrate(150);
        rice.setProtein(50);
        rice.setCalories(180);
        //rice.setFat(0); 지방은 필요가 없으므로 제외
    }
}
```

* 단점
- 하나의 객체를 완성 시키기 위해 메서드를 여러 개 호출해야 함.
- 객체의 일관성이 무너질 수 있음.(★)
생성자를 사용하는 경우에는 필수 매개변수가 지정되어있기 때문에 생성자에서 전달받은 매개변수들이 유효한 값인지만 확인하면 되지만,
자바빈즈 방식의 경우 실수로 필수 매개변수를 setter 메소드로 셋팅하지 않는다면 객체의 일관성에 문제가 발생할 수 있음.

ex) 자동차 객체
```java
public class Car {
    private String model; //필수
    private String body; //필수
    private String wheels; //필수
    private String sheet; //선택
    private String navigation; //선택

    public Car() {};

    public void setModel(String model) { this.model = model; }
    public void setBody(String body) { this.body = body; }
    public void setWheels(String wheels) { this.wheels = wheels; }
    public void setSheet(String sheet) { this.sheet = sheet; }
    public void setNavigation(String navigation) { this.navigation = navigation; }
}
```
```java
public class myCar {

    public static void main(String args[]) {
        Car myCar = new Car();

        myCar.setModel("528i");
        myCar.setBody("steel");
    }
}
```
- myCar 객체 생성 후, setWheels 메소드를 사용하지 않았기 때문에 정상적인 자동차 객체라고 할 수 없음. (일관성이 깨진 상태)
- 어딘가에서 생성해놓은 해당 객체를 사용하게 되면 런타임 시 문제가 발생할 수 있으며, 문제에 대한 디버깅도 쉽지 않음.

## 3. 빌더 패턴
- 점층적 생성자 패턴의 안전성과 자바빈즈 패턴의 가독성을 겸비한 객체생성 방식

 1) 사용자는 필요한 객체를 직접 만드는 대신, 필수 매개변수 만으로 구성된 빌더 객체를 생성한다.
 2) 이후 빌더 객체 내부에 있는 선택 매개변수들은 setter 메서드를 호출하여 설정
 3) 마지막으로 매개변수가 없는 build 메서드를 호출하여 최종 객체를 얻음.
```java
public class CarBuilderEx {
    private String model; //필수
    private String body; //필수
    private String wheels; //필수
    private String sheet; //선택
    private String navigation; //선택

    //생성자 파라미터로 builder 사용
    private CarBuilderEx(CarBuilder builder) {
        this.model = builder.model;
        this.body = builder.body;
        this.wheels = builder.wheels;
        this.sheet = builder.sheet;
        this.navigation = builder.navigation;
    }

    public static class CarBuilder {
        //필수 매개변수
        private String model;
        private String body;
        private String wheels;

        //선택 매개변수
        private String sheet = "";
        private String navigation = "";

        public CarBuilder(String model, String body, String wheels) {
            this.model = model;
            this.body = body;
            this.wheels = wheels;
        }

        public CarBuilder setSheet(String val) {
            this.sheet = val;
            return this; //Builder를 리턴함으로써 메소드를 연달아 사용할 수 있도록 함.
        }

        public CarBuilder setNavi(String val) {
            this.navigation = val;
            return this;
        }

        public CarBuilderEx build() {
            return new CarBuilderEx(this);
        }
    }
}
```
```java
public class myBuilderCar {
    public static void main(String args[]) {
        CarBuilderEx myCar = (new CarBuilderEx.CarBuilder("528i", "steel", "Kumho")).setSheet("직물시트").build();
        //1. CarBuilder 객체를 생성한 뒤, build 메소드로 메인 객체인 CarBuilderEx를 생성.
    }
}
```