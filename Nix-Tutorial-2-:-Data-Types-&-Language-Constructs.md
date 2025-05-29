This guide introduces the **types of data** in Nix and the main language features, with simple explanations, icons, and real examples for newcomers.

---

## 📝 Table of Contents

1. [Data Types Overview](#data-types-overview)
2. [Primitive Types](#primitive-types-🔢)

   * [Integer](#1-integer-🧮)
   * [Float](#2-float-🌊)
   * [Boolean](#3-boolean-🔘)
   * [String](#4-string-💬)
   * [Path](#5-path-📁)
   * [Null](#6-null-🚫)
3. [Compound Types](#compound-types-📚)

   * [Attribute Set](#1-attribute-set-🔑)
   * [List](#2-list-📋)
   * [Function](#3-function-🔧)
   * [External (Advanced)](#4-external-🧩)
4. [String Context (Advanced)](#string-context-🧵)
5. [Nix Language Constructs](#nix-language-constructs-⚙️)

   * [Basic Literals](#1-basic-literals)
   * [Attribute Sets](#2-attribute-sets)
   * [Recursive Sets](#3-recursive-sets)
   * [Let-Expressions](#4-let-expressions)
   * [Inheriting Attributes](#5-inheriting-attributes)
   * [Functions](#6-functions)
   * [Conditionals](#7-conditionals)
   * [Assertions](#8-assertions)
   * [With-Expressions](#9-with-expressions)
   * [Comments](#10-comments)
   * [String Literals](#11-string-literals)
   * [Identifiers & Names](#12-identifiers--names)
6. [String Interpolation](#string-interpolation-💡)
7. [Operators](#operators-➕)
8. [Summary Table](#summary-table-📖)
9. [Further Reading](#further-reading-🔗)

---

## Data Types Overview

Every value in Nix has a type. Knowing these types helps you write correct and maintainable Nix expressions.

---

## Primitive Types 🔢

### 1. Integer 🧮

* **Description:** Signed 64-bit numbers, e.g., `123`, `-42`
* **Example:**

  ```nix
  let
    a = 5;
    b = -3;
  in a + b  # Result: 2
  ```
* **Check type:** `builtins.isInt a` → `true`

---

### 2. Float 🌊

* **Description:** 64-bit floating-point numbers, e.g., `1.5`, `-0.02`, `.1e5`
* **Example:**

  ```nix
  let pi = 3.1415;
  in pi * 2  # Result: 6.283
  ```
* **Check type:** `builtins.isFloat pi` → `true`

---

### 3. Boolean 🔘

* **Description:** Only two values: `true` or `false`
* **Example:**

  ```nix
  let flag = true;
  in if flag then "Yes" else "No"  # Result: "Yes"
  ```
* **Check type:** `builtins.isBool flag` → `true`

---

### 4. String 💬

* **Description:** Immutable sequence of bytes (not characters!); written with double quotes `"foo"` or indented strings `''foo''`
* **Example:**

  ```nix
  let msg = "Hello, Nix!";
  in msg
  ```

  ```nix
  let multi = ''
    Line 1
    Line 2
  '';
  in multi
  ```
* **Check type:** `builtins.isString msg` → `true`

---

### 5. Path 📁

* **Description:** POSIX-style file paths (e.g., `./file.txt`, `/etc/hosts`). Paths and strings are *not* the same.
* **Example:**

  ```nix
  let f = ./file.txt;  # relative path
      g = /etc/hosts;  # absolute path
  in f
  ```
* **Check type:** `builtins.isPath f` → `true`

**Note:**
Paths are *resolved relative to their base directory*.
`"./foo.txt"` (as a string) is different from `./foo.txt` (as a path).

---

### 6. Null 🚫

* **Description:** The single value `null` (like "nothing" or "None" in other languages)
* **Example:**

  ```nix
  let val = null;
  in if val == null then "empty" else "not empty"
  ```
* **Check type:** `val == null` → `true`

---

## Compound Types 📚

### 1. Attribute Set 🔑

* **Description:** Key-value pairs, like dictionaries or objects in other languages.
* **Example:**

  ```nix
  let
    person = { name = "Alice"; age = 30; };
  in person.name  # Result: "Alice"
  ```
* **Check type:** `builtins.isAttrs person` → `true`

**Access keys:** `set.key`
**Nested sets:** `{ a = { b = 2; }; }` → access with `.a.b`

---

### 2. List 📋

* **Description:** Ordered collections (arrays) of values, in square brackets.
* **Example:**

  ```nix
  let
    xs = [ 1 2 3 ];
  in builtins.length xs  # Result: 3
  ```
* **Check type:** `builtins.isList xs` → `true`

**Access elements:** `builtins.elemAt xs 0` → `1`

---

### 3. Function 🔧

* **Description:** Functions are *first-class* in Nix. You can pass them around, store them, and call them.
* **Example:**

  ```nix
  let
    inc = x: x + 1;
  in inc 4  # Result: 5
  ```

  ```nix
  let
    add = { x, y }: x + y;
  in add { x = 2; y = 3; }  # Result: 5
  ```
* **Check type:** `builtins.isFunction inc` → `true`

---

### 4. External 🧩 (Advanced)

* **Description:** Opaque values created by plugins. Usually not used in everyday Nix code.
* **Example:**
  *Not commonly encountered for new users.*

---

## String Context 🧵 (Advanced)

* **String context** is metadata that tracks where a string came from (for reproducibility).
* **You don’t need to deal with string context directly.**
* **Checking context:**

  ```nix
  builtins.hasContext "hello"  # false
  ```

  ```nix
  builtins.getContext (builtins.storePath "/nix/store/xyz-foo")
  ```
* **Clearing context:**

  ```nix
  builtins.unsafeDiscardStringContext someString
  ```
* Most users never need to touch this—just know it exists!

---

## Nix Language Constructs ⚙️

### 1. Basic Literals

* **String:** `"hello"`, `''multi-line''`
* **Number:** `42`, `1.2`, `-7`
* **Path:** `./foo.txt`, `/etc/passwd`
* **List:** `[ 1 2 3 ]`
* **Attribute set:** `{ key = "val"; }`

---

### 2. Attribute Sets

* **Define:**

  ```nix
  { a = 1; b = "foo"; }
  ```
* **Access:**

  ```nix
  { a = 1; } .a  # 1
  ```
* **Default value:**

  ```nix
  { a = 1; } .b or 42  # 42
  ```
* **Complex keys:**

  ```nix
  { "foo bar" = 123; }."foo bar"  # 123
  ```

---

### 3. Recursive Sets

* **Allow self-reference among keys:**

  ```nix
  rec {
    x = y;
    y = 10;
  }.x  # Result: 10
  ```

---

### 4. Let-Expressions

* **Define local variables:**

  ```nix
  let a = 1; b = 2; in a + b  # 3
  ```

---

### 5. Inheriting Attributes

* **Copy from scope or other set:**

  ```nix
  let x = 5; in { inherit x; y = 3; }  # { x = 5; y = 3; }
  ```

  ```nix
  let set = { a = 1; b = 2; };
  in { inherit (set) a; }
  # { a = 1; }
  ```

---

### 6. Functions

* **Anonymous function:**

  ```nix
  x: x * 2
  ```
* **Function with attribute set as argument:**

  ```nix
  { a, b }: a + b
  ```
* **Default value for function argument:**

  ```nix
  { x, y ? 5 }: x + y
  ```

  ```nix
  ( { x, y ? 2 }: x * y ) { x = 3; }  # 6
  ```

---

### 7. Conditionals

* **If-else:**

  ```nix
  if true then "yes" else "no"
  ```

---

### 8. Assertions

* **Check conditions, fail early if not met:**

  ```nix
  assert 1 < 2; "ok"  # "ok"
  assert false; "fail"  # Error!
  ```

---

### 9. With-Expressions

* **Bring all attributes into scope:**

  ```nix
  let as = { x = 1; y = 2; };
  in with as; x + y  # 3
  ```

---

### 10. Comments

* **Single line:** `# Comment`
* **Multi-line:**

  ```nix
  /*
  Block comment
  */
  ```

---

### 11. String Literals

* **Normal:** `"Hello, Nix!"`
* **Indented/multi-line:**

  ```nix
  ''
    First line
    Second line
  ''
  ```

---

### 12. Identifiers & Names

* **Start with a letter or `_`.**
* **Can contain letters, digits, `_`, `'`, `-`.**
* **Some words are reserved (like `let`, `if`, `else`).**

---

## String Interpolation 💡

* **Insert variables or expressions into strings with `${...}`**
* **Example:**

  ```nix
  let name = "world";
  in "Hello, ${name}!"  # "Hello, world!"
  ```
* **In attribute names:**

  ```nix
  let key = "foo";
  in { ${key} = 123; }
  # { foo = 123; }
  ```

---

## Operators ➕

**Arithmetic:** `+`, `-`, `*`, `/`
**Comparison:** `<`, `>`, `==`, `!=`, `<=`, `>=`
**Logical:** `&&`, `||`, `!`, `->` (implication)
**Update sets:** `//`
**String concat:** `+`
**List concat:** `++`
**Path concat:** `+`

* **Example:**

  ```nix
  ( { a = 1; } // { b = 2; } )  # { a = 1; b = 2; }
  [ 1 2 ] ++ [ 3 4 ]  # [ 1 2 3 4 ]
  ```

---

## Summary Table 📖

| Type          | Example          | Check Type                   |
| ------------- | ---------------- | ---------------------------- |
| Integer       | `123`            | `builtins.isInt 123`         |
| Float         | `3.14`           | `builtins.isFloat 3.14`      |
| Boolean       | `true`           | `builtins.isBool true`       |
| String        | `"foo"`          | `builtins.isString "foo"`    |
| Path          | `./file.txt`     | `builtins.isPath ./file.txt` |
| Null          | `null`           | `val == null`                |
| Attribute Set | `{ a = 1; }`     | `builtins.isAttrs {}`        |
| List          | `[ 1 2 3 ]`      | `builtins.isList [1]`        |
| Function      | `x: x + 1`       | `builtins.isFunction (x: x)` |
| External      | *Plugin-defined* | *N/A*                        |

---

## Further Reading 🔗

* [Nix Manual: Data Types](nix-manual)
* [Nix Pills](nix-pills)
* [NixOS Wiki: Nix Expression Language](nixos-wiki)

---
