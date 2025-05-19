```java 

public class SwapToNumberUsingSubstring{

public static void main(String args[]){

          int firstNumber = 123; 
          int secondNumber = 456;


       // converting to integer to string 

         String firstStringNumber = String.valueOf(firstNumber);   
         String secondStringNumber = String.valueOf(secondNumber);

         firstStringNumber = firstStringNumber + secondStringNumber;   // "123456"
   
         secondStringNumber = firstStringNumber.substring(0, firstStringNumber.length() - secondStringNumber.length());  // "123"
         firstStringNumber = firstStringNumber.substring(secondStringNumber.length());

       // convert back to number 

       int num1 = Integer.parseInt(firstStringNumber);
       int num2 = Integer.parseInt(secondStringNumber);

     // printing it on terminal or cmd 

     System.out.println(num1);
     System.out.println(num2);
  
    
}


}

```