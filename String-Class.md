* String 클래스는 다른 참조 클래스와 다르게 new 연산자 없이도 객체를 생성할 수 있다.
* new 연산자 없이 객체를 생성할 때는 상수 영역에 생성된다.
* String은 메소드를 호출한다 하더라도 내부의 값이 변하지 않는다.
* String이 가지고 있는 메소드중 String을 반환하는 메소드는 모두 새로운 String을 생성해서 반환한다.

```
public class HelloWorld{
        public static void main(String[] args) {
                String str1 = "Hello";
                
                String str2 = new String("Hi");
                
                System.out.println(str2);
                System.out.println(str2.substring(1));
                System.out.println(str2);
               
        }
}
```

* 참조 변수의 데이터 값이 같은지 확인하려면 참조변수1.equals(참조변수2)
```
public class HelloWorld{
        public static void main(String[] args) {
                String str1 = new String("Hello");
                
                String str2 = new String("Hi");
                
                if(str1.contentEquals(str2))
                	System.out.println("str1과 str2의 값은 같습니다.");
                else
                	System.out.println("str1과 str2의 값은 다릅니다.");
               
        }
}
```



