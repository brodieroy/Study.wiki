## 0. 복잡한 인스턴스 조립하기 - Builder
## 1. 무작정 소스를 다운받아서 봅시다. A2, A3, A4, Sample가 있더군요.
## 2. Sample을 봅시다.
Builder.java
```java
public abstract class Builder {
    public abstract void makeTitle(String title);
    public abstract void makeString(String str);
    public abstract void makeItems(String[] items);
    public abstract void close();
}
```

Director.java
```java
public class Director {
    private Builder builder;
    public Director(Builder builder) {      // Builder의 하위클래스의 인터스턴스가 주어지므로
        this.builder = builder;             // builder 필드에 저장해둔다.
    }
    public void construct() {             // 문서구축
        builder.makeTitle("Greeting");              // 타이틀
        builder.makeString("아침과 낮에");     // 문자열
        builder.makeItems(new String[]{             // 개별항목
            "좋은 아침입니다.",
            "안녕하세요.",
        });
        builder.makeString("밤에");                 // 별도의 문자열
        builder.makeItems(new String[]{             // 별도의 개별항목
            "안녕하세요",
            "안녕히 주무세요",
            "안녕히 계세요",
        });
        builder.close();                 // 문서를 완성시킨다.
    }
}
```
HTMLBuilder.java
```java
import java.io.*;

public class HTMLBuilder extends Builder {
    private String filename;                                    // 작성할 파일명
    private PrintWriter writer;                                 // 파일에 기술할 PrintWriter
    public void makeTitle(String title) {                       // HTML파일에서의 타이틀
        filename = title + ".html";                                 // 타이틀을 기초로 파일명을 결정
        try {
            writer = new PrintWriter(new FileWriter(filename));     // PrintWriter를 만든다.
        } catch (IOException e) {
            e.printStackTrace();
        }
        writer.println("<html><head><title>" + title + "</title></head><body>");    // 타이틀을 출력
        writer.println("<h1>" + title + "</h1>");
    }
    public void makeString(String str) {                        // HTML파일에서의 문자열
        writer.println("<p>" + str + "</p>");                       // <p>태그로 출력
    }
    public void makeItems(String[] items) {                     // HTML파일에서의 개별항목
        writer.println("<ul>");                                     // <ul>과<li>로 출력
        for (int i = 0; i < items.length; i++) {
            writer.println("<li>" + items[i] + "</li>");
        }
        writer.println("</ul>");
    }
    public void close() {                                       // 문서의 완성
        writer.println("</body></html>");                           // 태그를 닫는다.
        writer.close();                                             // 파일을 닫는다.
    }
    public String getResult() {                                 // 완성한 문서
        return filename;                                            // 파일명을 반환한다.
    }
}

```
TextBuilder.java
```java
public class TextBuilder extends Builder {
    private StringBuffer buffer = new StringBuffer();           // 필드의 문서를 구축한다.
    public void makeTitle(String title) {                       // 일반텍스트의 제목
        buffer.append("==============================\n");          // 장식선
        buffer.append("『" + title + "』\n");                       // 사용한 타이틀
        buffer.append("\n");                                        // 빈 행
    }
    public void makeString(String str) {                        // 일반 텍스트에서의 문자열
        buffer.append('■' + str + "\n");                           // ■ 글머리 기호 붙은 문자열
        buffer.append("\n");                                        // 빈행
    }
    public void makeItems(String[] items) {                     // 일반 텍스트에서의 개별항목
        for (int i = 0; i < items.length; i++) {
            buffer.append("●" + items[i] + "\n");                // ●
        }
        buffer.append("\n");                                        // 빈행
    }
    public void close() {                                       // 문서의 완성
        buffer.append("==============================\n");          // 장식선
    }
    public String getResult() {                                 // 완성한 문서
        return buffer.toString();                                   // StringBuffer를 String으로 변환
    }
}
```
Main.java
```java
public class Main {
    public static void main(String[] args) {
        if (args.length != 1) {
            usage();
            System.exit(0);
        }
        if (args[0].equals("plain")) {
            TextBuilder textbuilder = new TextBuilder();
            Director director = new Director(textbuilder);
            director.construct();
            String result = textbuilder.getResult();
            System.out.println(result);
        } else if (args[0].equals("html")) {
            HTMLBuilder htmlbuilder = new HTMLBuilder();
            Director director = new Director(htmlbuilder);
            director.construct();
            String filename = htmlbuilder.getResult();
            System.out.println(filename + "가 작성되었습니다.");
        } else {
            usage();
            System.exit(0);
        }
    }
    public static void usage() {
        System.out.println("Usage: java Main plain      일반텍스트로 문서 작성");
        System.out.println("Usage: java Main html       HTML, 파일로 문서작성");
    }
}
```

### UML을 통한 확인
![UML_Builder_Pattern](https://raw.githubusercontent.com/brodieroy/brodieroy.github.com/master/images/UML_Builder_Pattern.png)

##### 설명
* Builder Pattern에서는 Director이 Builder의 역할을 제어합니다. 하지만 [https://github.com/brodieroy/Study/wiki/Chapter-03-Template-Method---%ED%95%98%EC%9C%84-%ED%81%B4%EB%9E%98%EC%8A%A4%EC%97%90%EC%84%9C-%EA%B5%AC%EC%B2%B4%EC%A0%81%EC%9C%BC%EB%A1%9C-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0]