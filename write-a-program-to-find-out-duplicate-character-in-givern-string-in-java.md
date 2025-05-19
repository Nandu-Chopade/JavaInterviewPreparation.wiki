```java
public class DuplicateCharFound{


   public static void main(String args[]){

      
       String str = "Hackerearth".toLowerCase();

       char[] ch = str.toCharArray();

      boolean anyDuplicateFound = false;

     for(int i = 0 ; i < ch.length ; i++){

         if(ch[i] != '0'){
       
           boolean foundDuplicate = false;

          for(int j = i + 1 ; j < ch.length ; j++){

           if(ch[i] == ch[j]){

               ch[j] = '0';
               foundDuplicate = true;

           }
         
        }  

          if(ch[i] != '0' && foundDuplicate){System.out.println("Duplicate are " + ch[i] );  anyDuplicateFound = true; } 
      }
      
    }
     if(!anyDuplicateFound){System.out.println("No Duplicate Found ");} 
  }
}
```