# 🧾 Question: Lexicographically Smallest and Largest Substrings
### Problem Statement:

##  Given a string s and an integer k, write a method that finds and returns the lexicographically smallest and lexicographically largest substrings of length k.

### You should:

* Extract all possible substrings of length k from the given string.

* Sort them lexicographically (dictionary order).

* Return the first and last substrings from the sorted list.

Function Signature:

```java
public static String getSmallestAndLargest(String s, int k)
```
---
## Input:

A single string s (1 ≤ |s| ≤ 1000), containing only lowercase English letters.

An integer k (1 ≤ k ≤ |s|)
---

## Output:

## Return a string with two lines:

- The first line contains the lexicographically smallest substring of length k.

- The second line contains the lexicographically largest substring of length k.
---
## Example Input:
```java
welcometojava
3
```
## Example Output:

```java
ava
wel
```
### Explanation: 
## All substrings of length 3 are:
  - wel, elc, lco, com, ome, met, eto, toj, oja, jav, ava

### After sorting: 
 - ava, com, elc, eto, jav, lco, met, oja, ome, toj, wel

### So:

- Smallest = ava

- Largest = wel

# SOLUTION -->
```java
import java.util.Scanner;

public class Solution {
       
    public static String getSmallestAndLargest(String s, int k) {
      
          int n = s.length() - k + 1;
          String[] word = new String[n];
          
         for(int i = 0 ; i <= s.length() - k + 1 ; i++){
             word[i] = s.substring(i , i + k );
         }
         
          for (int i = 0; i < word.length - 1; i++) {
            for (int j = i + 1; j < word.length; j++) {
                if (word[i].compareTo(word[j]) > 0) {
                    // swap
                    String temp = word[i];
                    word[i] = word[j];
                    word[j] = temp;
                }
            }
        }

         
        String smallest = "";
        String largest = "";
        
        return smallest + "\n" + largest;
    }


    public static void main(String[] args) {
        Scanner scan = new Scanner(System.in);
        String s = scan.next();
        int k = scan.nextInt();
        scan.close();
      
        System.out.println(getSmallestAndLargest(s, k));
    }
}
```