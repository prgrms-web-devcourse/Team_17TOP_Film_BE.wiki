## IntelliJ에 Google Java Style Guide 적용하기

Google Java Style Guide는 구글에서 자바를 사용할 때 코드를 작성하는 사람, 읽는 사람의 편의성을 위해 양식을 통일한 것이다.

구글 자바 스타일 가이드 링크 : [https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html)


이러한 양식은 IntelliJ에서 한번에 적용시킬 수 있는 방법이 있다.

https://github.com/google/styleguide

이 링크에서 intellij-java-google-style.xml 을 다운받고,

File > Settings > Code Style로 들어간다 (ctrl + Alt+ s).

상단의 톱니바퀴 모양을 누르고, Import Scheme > IntelliJ IDEA code style scheme을 선택한다.

그리고 다운 받은 intellij-java-google-style.xml 을 선택한다.

## **추가 적용**

코드에서 들여쓰기는 Tab을 사용한 것이 아닌 space를 사용해야하고

Tab size, indent, continuation indent를 모두 4로 적용한다.


[참고링크](https://www.notion.so/backend-devcourse/Convention-e97772ebc10a46c68a1aed86e86d5b9a#d45c43ec7ee54ac8b6c2d51e305831b9)