# Internal Working of HashMap in Java (Marathi + English)

## 🔑 Real-world Analogy:
Imagine a library where each book has a unique code (key).
The library has a large bookshelf (array of buckets). When placing a book,
the code determines which rack (index) it goes to.

## 🎠 Step-by-Step Internal Working:

### ✅ Step 1: Key चा `hashCode()` काढतो
Each key वर `hashCode()` method apply केली जाते.  
उदा. `"apple".hashCode()` → 93029210 (example)

### ✅ Step 2: Index काढण्यासाठी formula वापरतो
```java
index = hashCode % capacity (bucket array size)
```
उदा. `93029210 % 16 → index 2`

### ✅ Step 3: Entry टाकतो (`Node<K,V>`)
Each bucket मध्ये key-value pair store होतं as a `Node` object:
```java
class Node<K, V> {
    final int hash;
    final K key;
    V value;
    Node<K, V> next;
}
```

### ✅ Step 4: Collision Handling – Two keys same index ला गेले तर?
- HashMap uses **Separate Chaining (LinkedList)**
- Java 8 पासून, जर linked list > 8 elements झाली, तर ती **balanced tree (Red-Black Tree)** मध्ये convert होते

### ✅ Step 5: Retrieve value by key (`get(key)`)
- First `hashCode()` काढतो → then index → मग त्या bucket मध्ये traverse करून matching key शोधतो
- `equals()` method वापरतो key match साठी

## 🔧 Diagram (Text Format):
```
HashMap (buckets):

Index 0:  null  
Index 1:  null  
Index 2:  [Node(key="apple", value=100)] → [Node(key="ball", value=200)]  
Index 3:  null  
...
```

## ⚡ Interview-Worthy Notes:
- HashMap is **not thread-safe**
- Load factor default = **0.75** (resize when 75% full)
- Initial capacity default = **16**
- Use of `hashCode()` + `equals()` is **very important**
- Java 8+: Uses **LinkedList → Tree** transition for performance boost

