## 0. 기능 계층과 구현 계층 분리하기 - Bridge 패턴
## 1. 무작정 소스를 다운받아서 봅시다. A1, A2, A3, Sample가 있더군요.
## 2. Sample을 봅시다.
### 기능 클래스 계층, 구현 클래스 계층의 이해가 필요하다.
####AbstractClass
#### └─ConcreteClass
####기능을 추가하기 위한것도, 새로운 메소드를 추가하기 위한것도 아니다.

Display .java
```java
public class Display {
    private DisplayImpl impl;
    public Display(DisplayImpl impl) {
        this.impl = impl;
    }
    public void open() {
        impl.rawOpen();
    }
    public void print() {
        impl.rawPrint();
    }
    public void close() {
        impl.rawClose();
    }
    public final void display() {
        open();
        print();                    
        close();
    }
}
```

DisplayImpl.java
```java
public abstract class DisplayImpl {
    public abstract void rawOpen();
    public abstract void rawPrint();
    public abstract void rawClose();
}
```

CountDisplay.java
```java
public class CountDisplay extends Display {
    public CountDisplay(DisplayImpl impl) {
        super(impl);
    }
    public void multiDisplay(int times) {       // times회 반복해서 표시한다.
        open();
        for (int i = 0; i < times; i++) {
            print();
        }
        close();
    }
}
```

StringDisplayImpl  .java
```java
public class StringDisplayImpl extends DisplayImpl {
    private String string;                              // 표시해야할 문자열 단뒤
    private int width;                                  // 바이트 단위로 계산할 문자열의 '길이
    public StringDisplayImpl(String string) {           //생성자에서 전달된 문자열 Stringg을
        this.string = string;                               //필드에 기억해 둔다.
        this.width = string.getBytes().length;              //그리고 바이트 단위이ㅢ 길이도 필드에 기억해ㄷ구고 나중에 사용한다.
    }
    public void rawOpen() {
        printLine();
    }
    public void rawPrint() {
        System.out.println("|" + string + "|");         // 앞뒤에 "|"를 붙여서 표시한다.
    }
    public void rawClose() {
        printLine();
    }
    private void printLine() {
        System.out.print("+");                       // 테투리의 모서리를 표현하는 "+"마크를 표시한다.
        for (int i = 0; i < width; i++) {               // width개의 "-"를 표시해서 
            System.out.print("-");                      // 테두리 선으로 이용한다.
        }
        System.out.println("+");                        // 테두리의 모서리를 표현하는 "+"마크를 표시한다.
    }
}

```

Main  .java
```java
public class Main {
    public static void main(String[] args) {
        Display d1 = new Display(new StringDisplayImpl("Hello, Japan."));
        Display d2 = new CountDisplay(new StringDisplayImpl("Hello, World."));
        CountDisplay d3 = new CountDisplay(new StringDisplayImpl("Hello, Universe."));
        d1.display();
        d2.display();
        d3.display();
        d3.multiDisplay(5);
    }
}

```

