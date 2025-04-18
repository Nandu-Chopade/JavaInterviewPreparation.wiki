🔥 Code Example: Function + Predicate

```java

import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("nandu", "ravi", "sneha", "pooja", "sagar");

        // Function: नावाचं uppercase मध्ये conversion
        Function<String, String> toUpperCase = name -> name.toUpperCase();

        // Predicate: नाव 'S' ने सुरू होतं का?
        Predicate<String> startsWithS = name -> name.startsWith("S");

        // Step-by-step: uppercase conversion → filter → collect
        List<String> result = names.stream()
                .map(toUpperCase)         // FUNCTION वापरतो (nandu -> NANDU)
                .filter(startsWithS)      // PREDICATE वापरतो (NANDU.startsWith("S")?)
                .collect(Collectors.toList());

        result.forEach(System.out::println);
    }
}

```
---

🔍 Dry Run + Explanation (Line by Line)

names =
[
  "nandu",
  "ravi",
  "sneha",
  "pooja",
  "sagar"
]


✅ Function<String, String> toUpperCase = name -> name.toUpperCase();
Function<T, R> ही Functional Interface आहे.

इथे:

- T = String (input)

- R = String (output)

हे काय करतं?

- name.toUpperCase() → input नाव uppercase मध्ये convert करतं.


![image](https://github.com/user-attachments/assets/ff9d6eec-285e-4f64-9f49-040121ed5f08)






