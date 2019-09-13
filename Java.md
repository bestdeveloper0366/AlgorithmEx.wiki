# [Java 1.8 API doc](https://docs.oracle.com/javase/8/docs/api/)

## StringTokenizer
> StringTokenizer 클래스는 StringTokenizer 객체를 생성하여 구분자로 문자열을 나눈 후, 나눈 문자열을 Token 단위로 접근이 가능하다.  

> Class StringTokenizer  
  java.lang.Object  
  java.util.StringTokenizer  

* StringTokenizer클래스에는 구분자로 나눈 문자열을 접근하기 위해 hasMoreElements()와 hasMoreTokens() 메소드가 있는데,  
hasMoreElements()가 내부적으로 hasMoreTokens()를 호출하므로 통상적으로 hasMoreTokens() 사용 추천

## String의 split(String regex) 메소드
> String 객체 splite() 메소드를 이용하여 구분자를 지정하고, 지정한 구분자로 문자열을 나누고 split()의 return Type은 String 배열이다.

## StringTokenizer와 String splite() 코드 예시  

     StringTokenizer st = new StringTokenizer("this is a test");
          while (st.hasMoreTokens()) {
              System.out.println(st.nextToken());
          }
      
      String[] result = "this is a test".split("\\s");
          for (int x=0; x<result.length; x++)
              System.out.println(result[x]);

**prints the following output:**  

    this
    is
    a
    test


## String
> 문자열을 담는 immutable(불변) 객체.  
String끼리의 연산이 있을 경우 새로운 String 객체를 생성하기 때문에 메모리 할당과 해제 작업이 늘어난다.  
따라서 String 연산 작업이 많을 경우에는 성능적으로 좋지 않았지만, JDK 1.5 버전 이후부터 컴파일 단계에서 StringBuilder로 컴파일 하도록 변경 됨. (성능상의 큰 이슈는 없는 걸로 확인)

## StringBuilder
> 문자열을 담는 mutable(가변)객체  
### StringBuilder Method
* Append(string value) : 기존 문자열 뒤에 새로운 문자열 추가  
* Insert(int index, string value) : index위치에 value 문자열을 삽입  
* Remove(int startIndex, int length) : startIndex에서 부터 length 길이에 해당하는 문자열 삭제  
* Replace(char oldChar, char newChar) : oldChar에서 newChar로 문자열을 대체  

## StringBuffer
> 문자열을 담는 mutable(가변)객체
* thread-safe (multiple thread 환경에서 안전한 클래스)
* synchronization 적용

> Theard 환경에서 StringBuffer와 StringBuilder 속도 차이

     StringBuffer stringBuffer = new StringBuffer();
     StringBuilder stringBuilder = new StringBuilder();     

     new Thread(() -> {
         for(int i=0; i<10000; i++) {
             stringBuffer.append(i);
             stringBuilder.append(i);
         }
     }).start();     

     new Thread(() -> {
         for(int i=0; i<10000; i++) {
             stringBuffer.append(i);
             stringBuilder.append(i);
         }
     }).start();     

     new Thread(() -> {
         try {
             Thread.sleep(5000);     

             System.out.println("StringBuffer.length: "+ stringBuffer.length());
             System.out.println("StringBuilder.length: "+ stringBuilder.length());
         } catch (InterruptedException e) {
             e.printStackTrace();
         }
     }).start();     

     결과: 
         StringBuffer.length: 77780
         StringBuilder.length: 76412

## BufferedReader

## BufferedWriter

## Collection sort