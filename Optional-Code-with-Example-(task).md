# ✅ Task 1: Name Length
## 🧾 Description:
एका String name वर आधारित एक method लिहा जी खालील गोष्टी करते:

* जर name null नसेल तर त्याची length return करावी.

* जर name null असेल तर default length 0 return करावी.

🔧 Signature:
```java
public static int getNameLength(String name)

```
## 🎯 Hints:

- Optional.ofNullable()

- map()

- orElse()

```java
public class OptionalClassExample {

  public static int getNameLength(String name){
     Optional<String> returnName = Optional.ofNullable(name);
      int result = returnName.map(name -> name.length()).orElse(0);
     return result;
  }
 }
}

```

# ✅ Task 2: Email Formatter
## 🧾 Description:
### एक Optional<String> emailOpt दिलं आहे. जर email मध्ये value असेल तर त्याला lowercase मध्ये convert करा आणि return करा.
जर value नसल्यास return करा: "Email not provided".

## 🔧 Signature:
```java
public static String formatEmail(Optional<String> emailOpt)
```
## 🎯 Hints:

* map()

* orElse()
```java
public static String formatEmail(Optional<String> emailOpt){
  return emailOpt.map(String::toLowerCase)
           .orElse("Email not provided")
   
}
```

# ✅ Task 3: Safe Division
## 🧾 Description:
दोन Integer values a आणि b दिले आहेत.
जर b null असेल किंवा zero असेल तर return करा: "Cannot divide by zero"
नसल्यास, division करून result return करा (string म्हणून).

## 🔧 Signature:
```java
public static String safeDivide(Integer a, Integer b)

```
## 🎯 Hints:

Optional.ofNullable(b)

filter(val -> val != 0)

map(val -> a / val)


```java
public static String safeDivide(Integer a, Integer b){

                         return Optional.ofNullable(b)
                         .filter(val -> val != 0 )
                         .map( val -> a / val )
                         .map(String::valueOf)
                         .orElseThrow(() -> new ArithmeticException("Cannot divide by zero"));

}

```

# ✅ Task 4: Nested Optional (Bonus)
## 🧾 Description:
### User class आहे:
```java
class User {
    private Optional<Address> address;
    // getter, setter
}
```
```java
class Address {
    private Optional<String> city;
    // getter, setter
}
```
### एक method लिहा जी User पासून city मिळवते:

### जर user, address, किंवा city मधील कुठलीही value missing असेल, तर "City not available" return करावी.

## 🔧 Signature:

```java

public static String getCityFromUser(Optional<User> userOpt)
```
## 🎯 Hints:

* flatMap()

* map()

* orElse()


```java


public static String getCityFromUser(Optional<User> userOpt){
                  
       
                       
                   return  userOpt.map(User::getAddress)
                                  .map(Address::getCity)
                                  .orElse("City not available");

}
```

# ✅ Bonus Task 5: Optional vs Null Handling
## 🧾 Description:
एकाच function साठी दोन version तयार करा:

पारंपरिक null check वापरून

Optional वापरून

Function चे काम: एक string input घ्या, जर ती uppercase मध्ये असेल, तर ती print करा, अन्यथा काहीच करू नका.

### 🔧 Signature:

```java

public static void printIfUpperCaseTraditional(String input)
public static void printIfUpperCaseOptional(String input)
```


```java

public static void printIfUpperCaseTraditional(String input){

  if(input != null && input.equals(input.toUpperCase())){
        System.out.println(input);
   }

}
public static void printIfUpperCaseOptional(String input){
     Optional.ofNullable(input).filter(input -> input.equals(input.toUpperCase()) ).ifPresent( input -> System.out.println(input));
}
```


