## String
## StringBuilder
## StringBuffer
> thread-safe (multiple thread 환경에서 안전한 클래스)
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


## StringTokenizer

## BufferedReader
## BufferedWriter

## Collection sort