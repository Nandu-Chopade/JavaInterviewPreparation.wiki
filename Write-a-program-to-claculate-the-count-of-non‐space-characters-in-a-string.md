```java
public class CountNonSpaceCharecter {


      public static int countNonSpaceCharacter(String str){

              int count = 0;

    
             for(int i = 0 ; i < str.length(); i++){
                 
                  if(str.charAt(i) != ' '){
                    count++;
                  }
             }
            return count;
      }

   public static void main(String args[]){

     int count = countNonSpaceCharacter("This is a string " );

    System.out.println(count);


   }



}
```