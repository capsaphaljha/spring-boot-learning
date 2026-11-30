
## Wrapper Classes
Wrapper classes provide a way to use primitive data types (int, boolean, etc..) as objects.
The table below shows the primitive type and the equivalent wrapper class:

Primitive Data Type	Wrapper Class
byte	Byte
short	Short
int	Integer
long	Long
float	Float
double	Double
boolean	Boolean
char	Character

### Creating Wrapper Objects
To create a wrapper object, use the wrapper class instead of the primitive type. To get the value, you can just print the object:

```java
public class Main {
  public static void main(String[] args) {
    Integer myInt = 5;
    Double myDouble = 5.99;
    Character myChar = 'A';
    System.out.println(myInt);
    System.out.println(myDouble);
    System.out.println(myChar);
  }
}
```

## Generics
(get set banana)
- Generics allow you to write classes, interfaces, and methods that work with different data types, without having to specify the exact type in advance.
- This makes your code more flexible, reusable, and type-safe.

-- Why Use Generics?
  -- Code Reusability: Write one class or method that works with different data types.
  -- Type Safety: Catch type errors at compile time instead of runtime.
  -- Cleaner Code: No need for casting when retrieving objects.
eg :

```java
class Box<T> {
  T value; // T is a placeholder for any data type

  void set(T value) {
    this.value = value;
  }

  T get() {
    return value;
  }
}

public class Main {
  public static void main(String[] args) {
    // Create a Box to hold a String
    Box<String> stringBox = new Box<>();
    stringBox.set("Hello");
    System.out.println("Value: " + stringBox.get());

    // Create a Box to hold an Integer
    Box<Integer> intBox = new Box<>();
    intBox.set(50);
    System.out.println("Value: " + intBox.get());
  }
}
```

T is a generic type parameter. It's like a placeholder for a data type.

When you create a Box<String>, T becomes String.
When you create a Box<Integer>, T becomes Integer.

 Common Type Parameter Symbols

Java developers convention ke hisaab se in letters ka use karte hain:
• T – Type (koi bhi general class/data type)
• E – Element (Collections mein use hota hai, jaise List<E>)
• K – Key (Maps mein, jaise HashMap<K, V>)
• V – Value (Maps mein)
• N – Number

## Annotations

- Are the type of metadata / tags (extra information) that instruct to IDE, Compiler, or framework.

### Why Annotations?

- Compiler Instructions: Compiler ko warnings dikhane ya errors pakadne mein madad karte hain.
- Compile-time / Deployment-time Processing: Tools in tags ko padh kar automatic code ya configuration files generate kar sakte hain.
- Untime Processing: Kuch annotations program chalte waqt (Reflection ke zariye) read kiye jaate hain (jaise Spring mein @RestController ya @Autowired).

### Most Common Built-in Java Annotations


@Override - Batata hai ki child class ka method parent class ke method ko override kar raha hai. Agar method naam mein spelling mistake hui toh compiler turant error dega.

@Deprecated - Mark karta hai ki yeh method ya class purani ho chuki hai aur aage use nahi karni chahiye (IDE is par strikethrough line dikhata hai).

@SuppressWarnings - Compiler ki specific warnings (jaise "unchecked" ya "deprecation") ko chupane ke liye use hota hai.

@FunctionalInterface - Ensure karta hai ki interface mein sirf ek hi abstract method ho (Lambda expressions ke liye).

