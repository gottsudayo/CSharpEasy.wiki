## Differences Between This Language (“CSE”) and C#

### 1. Syntax

* **Semicolons are optional**
  In C#, every statement must end with `;`.
  In CSE, you can leave them out.

  ```csharp
  int x = 10   // OK, no semicolon needed
  Console.WriteLine(x)
  ```
* **Variable types can be omitted**
  In C#, you must specify the type.
  In CSE, the type is inferred automatically.

  ```csharp
  x = 5      // automatically int
  s = "hi"   // automatically string
  ```
* **Functions and classes are simplified**
  Instead of having to write
  `public static void Main(string[] args)`,
  a `Main` method is automatically created.
  Classes are also generated automatically from the file name if you don’t define one.

---

### 2. Shortcuts (all of them)

* **`im`** → `using`

  ```csharp
  im System.IO  // using System.IO;
  ```

* **`enter()`** → `Console.WriteLine()`

  ```csharp
  enter("Hello") // Console.WriteLine("Hello");
  ```

* **`print()`** → `Console.Write()`

  ```csharp
  print("hi")  // Console.Write("hi");
  ```

* **`init()`** → class constructor

  ```csharp
  class Person
      init(name)
          this.name = name
  ```

  → `public Person(string name) { this.name = name; }`

* **Control structures without parentheses**

  ```csharp
  if x>0 {
      enter(x)
  }
  while x<10 {
      x = x+1
  }
  sw option {
      case 1: enter("one")
  }
  for i in list {
      enter(i)
  }
  foreach i in list {
      enter(i)
  }
  ```

---

### 3. How to run

* **Interpreter execution**

  ```
  ce filename.cse
  ```

  → This works, but it’s *ridiculously slow*. Honestly, it’s slow as hell.
  Don’t expect any speed here.

* **Compile to C# and run**

  ```
  ce -c filename.cse
  ```

  → This translates the `.cse` file into `.cs`, then compiles it into an `.exe`.
  The namespace and exe name are automatically set to the filename.
  This version runs **much, much faster**.

---

### 4. Advantages

1. **Shorter code** – no semicolons, no type declarations needed.
2. **Close to C#** – everything gets translated into real C#, so it’s familiar.
3. **Automatic class handling** – top-level code is wrapped in a class and `Main`.
4. **Python-like simplicity** – easy to write without boilerplate.

---

### 5. Disadvantages

1. **Interpreter is slow as hell** – even small loops can crawl.
2. **Not 100% C# compatible** – some libraries and advanced features may not work.
3. **Type inference is too simple** – sometimes it guesses wrong and causes errors.
4. **Debugging can be confusing** – errors may point to auto-generated `Main` or class names.

---

### In short

**“It’s like Python in how simple it is to write, but it compiles down to C#. The interpreter is terribly slow, but compilation makes it much faster.”**
For a C# intermediate programmer, the fun part is skipping semicolons and types, using `init()`, `enter()`, and `print()` for quick, cleaner code.

---

note: It was made by ChatGPT
