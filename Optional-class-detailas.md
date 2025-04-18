### चला, Optional<T> क्लासवर सखोल समजून घेऊया. Java 8 मध्ये Optional ह्या class ने null values हाताळण्याचा एक वेगळा आणि सुरक्षित मार्ग दिला आहे. हे वापरून आपल्याला NullPointerException च्या problems वर नियंत्रण मिळवता येते.

## 🔥 Optional<T> काय आहे?
Optional<T> एक container class आहे, जी खालील दोन गोष्टी हाताळते:

- Value present आहे का नाही हे तपासते.

- Value present नसेल तर fallback value किंवा default return करायला मदत करते.

🔍 Optional<T>चे फायदे:
- NullPointerException च्या संभाव्य धोका टाळतो.

- कोड अधिक वाचनीय आणि सुरक्षित होतो.

- Optional.empty() वापरून आपण null value handle करू शकतो.

🔥 Optional चे मुख्य methods:
1. Optional.empty()
 Optional.empty() वापरून आपण एक empty Optional object तयार करू शकता, म्हणजे null value असलेल्या परिस्थितीला handle करण्यासाठी.

Example:
```java
Optional<String> emptyOpt = Optional.empty();
System.out.println(emptyOpt.isPresent()); // false

```