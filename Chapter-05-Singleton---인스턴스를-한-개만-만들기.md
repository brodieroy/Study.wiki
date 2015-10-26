## 1. 무작정 소스를 다운받아서 봅시다. Sample 외 무지 많습니다.
## 2. Sample을 봅시다.
Singleton.java
```java
public class Singleton {
    private static Singleton singleton = new Singleton();
    private Singleton() {                                 
        System.out.println("인스턴스를 생성했습니다.");
    }
    public static Singleton getInstance() {
        return singleton;
    }
}
```

Main.java
```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Start.");
        Singleton obj1 = Singleton.getInstance();
        Singleton obj2 = Singleton.getInstance();
        if (obj1 == obj2) {
            System.out.println("obj1과obj2는 같은 인스턴스입니다.");
        } else {
            System.out.println("obj1과obj2는 다른 인스턴스입니다.");
        }
        System.out.println("End.");
    }
}
```

### Singleton pattern의 클래스 다이어그램을 봅시다.
!(UML Singleton pattern)[https://raw.githubusercontent.com/brodieroy/brodieroy.github.com/master/images/UML_singleton_pattern.png]

