
# Java Coding Solutions


A collection of Java programming solutions covering Core Java, problem-solving, arrays, strings, and Object-Oriented Programming.

## Topics Covered
- Core Java Fundamentals
- Number Programs
- Arrays and Strings
- Searching and Sorting
- Object-Oriented Programming (OOP)

---

## 1. Basic Programs

### HelloWorld.java
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

### PrimeNumber.java
```java
public class PrimeNumber {
    public static void main(String[] args) {
        int n = 29;
        boolean prime = n > 1;

        for (int i = 2; i * i <= n; i++) {
            if (n % i == 0) {
                prime = false;
                break;
            }
        }
        System.out.println(prime ? "Prime" : "Not Prime");
    }
}
```

### Factorial.java
```java
public class Factorial {
    public static void main(String[] args) {
        int n = 5;
        long fact = 1;

        for (int i = 1; i <= n; i++)
            fact *= i;

        System.out.println(fact);
    }
}
```

### Fibonacci.java
```java
public class Fibonacci {
    public static void main(String[] args) {
        int a = 0, b = 1;

        for (int i = 0; i < 10; i++) {
            System.out.print(a + " ");
            int c = a + b;
            a = b;
            b = c;
        }
    }
}
```

### Palindrome.java
```java
public class Palindrome {
    public static void main(String[] args) {
        int n = 121, x = n, rev = 0;

        while (x > 0) {
            rev = rev * 10 + x % 10;
            x /= 10;
        }

        System.out.println(n == rev ? "Palindrome" : "Not Palindrome");
    }
}
```

---

## 2. Array Programs

### ReverseArray.java
```java
public class ReverseArray {
    public static void main(String[] args) {
        int[] a = {1, 2, 3, 4, 5};

        for (int i = a.length - 1; i >= 0; i--)
            System.out.print(a[i] + " ");
    }
}
```

### SecondLargest.java
```java
public class SecondLargest {
    public static void main(String[] args) {
        int[] a = {10, 20, 5, 8, 15};
        int max = Integer.MIN_VALUE;
        int second = Integer.MIN_VALUE;

        for (int x : a) {
            if (x > max) {
                second = max;
                max = x;
            } else if (x > second && x != max) {
                second = x;
            }
        }

        System.out.println(second == Integer.MIN_VALUE
                ? "No second largest" : second);
    }
}
```

### TwoSum.java
```java
import java.util.*;

public class TwoSum {
    public static void main(String[] args) {
        int[] a = {2, 7, 11, 15};
        int target = 9;
        Map<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < a.length; i++) {
            int diff = target - a[i];

            if (map.containsKey(diff)) {
                System.out.println(map.get(diff) + " " + i);
                return;
            }

            map.put(a[i], i);
        }

        System.out.println("No solution");
    }
}
```

---

## 3. String Programs

### ReverseString.java
```java
public class ReverseString {
    public static void main(String[] args) {
        String s = "Java";
        String rev = "";

        for (int i = s.length() - 1; i >= 0; i--)
            rev += s.charAt(i);

        System.out.println(rev);
    }
}
```

### Anagram.java
```java
import java.util.Arrays;

public class Anagram {
    public static void main(String[] args) {
        String a = "listen";
        String b = "silent";

        char[] x = a.toCharArray();
        char[] y = b.toCharArray();

        Arrays.sort(x);
        Arrays.sort(y);

        System.out.println(Arrays.equals(x, y)
                ? "Anagram" : "Not Anagram");
    }
}
```

### StringPalindrome.java
```java
public class StringPalindrome {
    public static void main(String[] args) {
        String s = "madam";
        String rev = new StringBuilder(s).reverse().toString();

        System.out.println(s.equals(rev)
                ? "Palindrome" : "Not Palindrome");
    }
}
```

---

## 4. Object-Oriented Programming

### Encapsulation.java
```java
class Student {
    private String name;

    public void setName(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

public class Encapsulation {
    public static void main(String[] args) {
        Student s = new Student();
        s.setName("Sami");
        System.out.println(s.getName());
    }
}
```

### Inheritance.java
```java
class Animal {
    void eat() {
        System.out.println("Animal eats");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks");
    }
}

public class Inheritance {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.eat();
        d.bark();
    }
}
```

### Polymorphism.java
```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}

public class Polymorphism {
    public static void main(String[] args) {
        Calculator c = new Calculator();
        System.out.println(c.add(10, 20));
        System.out.println(c.add(10, 20, 30));
    }
}
```

---

## 5. Searching Algorithms

### BinarySearch.java
```java
public class BinarySearch {
    public static void main(String[] args) {
        int[] a = {1, 3, 5, 7, 9};
        int target = 7;
        int l = 0, r = a.length - 1;

        while (l <= r) {
            int mid = l + (r - l) / 2;

            if (a[mid] == target) {
                System.out.println("Found at index " + mid);
                return;
            } else if (a[mid] < target) {
                l = mid + 1;
            } else {
                r = mid - 1;
            }
        }

        System.out.println("Not Found");
    }
}
```

---


