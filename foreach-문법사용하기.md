
파일명: Foo.java
```java
public class Foo {
  enum Week { 월, 화, 수, 목, 금, 토, 일 }

  public static void main(String args []) {

    // enum 타입을 foreach 로 출력
    for (Week day : Week.values()) { // Week.values()에는 Week 의 값들이 교대로 들어갑니다.
      System.out.println(day + "요일");
    }

    // 정수 배열을 foreach 로 출력
    int[] num = { 14, 54, 52, 26, 62, 55 };
    for (int i : num)
      System.out.println(i);

    // 문자열 배열을 foreach 로 출력
    String names[] = { "맹구", "배용준", "땡칠이", "장동건", "강수정", "송창식", "황당해", "고은아" };
    for (String s : names)
      System.out.println(s);
  }
} 
```

실행 결과:
```
월요일
화요일
수요일
목요일
금요일
토요일
일요일
14
54
52
26
62
55
맹구
배용준
땡칠이
장동건
강수정
송창식
황당해
고은아
```