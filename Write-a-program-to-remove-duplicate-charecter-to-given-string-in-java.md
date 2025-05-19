```java 

  import java.util.LinkedHashSet ;

public class RemoveDuplicateCharacter {


  public static String removeDuplicateCharacter(String input){

    String str = input.toLowerCase();
   
    char[] ch = str.toCharArray();

    LinkedHashSet<Character> uniqueCharacters = new LinkedHashSet<>();

     for(char charecter : ch ){
    
           if(!uniqueCharacters.contains(ch)){  // contains return true if contains value otherwise false
      
            uniqueCharacters.add(charecter );
          }   

     }

      StringBuilder result = new StringBuilder();

      for(char getChar : uniqueCharacters ){
         result.append(getChar);
      }
    
     return result.toString();
 }


    public static void main(String args[]){
   
      String setInput = "Hackerearth";
      String getResult = removeDuplicateCharacter(setInput);

      System.out.println(getResult);
   
  }

}


```