## 0. 복잡한 인스턴스 조립하기 - Builder
## 1. 무작정 소스를 다운받아서 봅시다. A2, A3, A4, Sample가 있더군요.
## 2. Sample을 봅시다.
** Builder .java**
```java
public abstract class Builder {
    public abstract void makeTitle(String title);
    public abstract void makeString(String str);
    public abstract void makeItems(String[] items);
    public abstract void close();
}
```
