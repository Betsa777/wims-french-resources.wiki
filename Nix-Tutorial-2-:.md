<html><head></head><body><p>Certainly! Below is a <strong>comprehensive and beginner-friendly Nix Language Tutorial</strong> based on your content and requirements.<br>
It is organized with:</p>
<ul>
<li>
<p><strong>Table of Contents</strong> (with emojis/icons)</p>
</li>
<li>
<p><strong>Section titles and subtitles</strong></p>
</li>
<li>
<p><strong>Clear explanations</strong></p>
</li>
<li>
<p><strong>Example code snippets</strong></p>
</li>
<li>
<p><strong>Simplified language</strong></p>
</li>
<li>
<p><strong>Glossary of common Nix built-ins</strong></p>
</li>
</ul>
<hr>
<h1>🦄 Nix Language Tutorial</h1>
<p>Welcome to your first steps in Nix! This guide covers essential <strong>built-in functions</strong> and concepts, with simple explanations and real examples. Whether you’re building packages, writing configuration, or scripting, this is for you.</p>
<hr>
<h2>📚 Table of Contents</h2>
<ol>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#what-is-nix">What is Nix?</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#nix-basics">Nix Basics</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#nix-built-ins-overview">Nix Built-ins Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#most-common-built-ins">Most Common Built-ins</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#1-abort-throw-and-error-handling-%F0%9F%9B%91">abort, throw, and error handling</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#2-simple-math-add-sub-mul-div-%E2%9E%95%E2%9E%96%E2%9C%96%EF%B8%8F%E2%9E%97">Simple math: add, sub, mul, div</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#3-working-with-lists-%F0%9F%93%8B">Working with lists</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#4-working-with-attribute-sets-%F0%9F%94%91">Working with attribute sets</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#5-strings-and-paths-%F0%9F%93%81">Strings and paths</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#6-importing-other-files-%F0%9F%93%A6">Importing other files</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#examples-%F0%9F%8C%9F">Examples</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#glossary-of-terms-built-ins-%F0%9F%93%9D">Glossary of Terms (Built-ins)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#helpful-links-%F0%9F%94%97">Helpful Links</a></p>
</li>
</ol>
<hr>
<h2>🧊 What is Nix?</h2>
<p><strong>Nix</strong> is a unique language designed for <em>declarative</em> package management and configuration.<br>
It powers <a href="https://nixos.org/">NixOS</a> but can be used on any Linux or macOS system.</p>
<p>Key features:</p>
<ul>
<li>
<p>Purely functional: outputs depend <em>only</em> on inputs.</p>
</li>
<li>
<p>Declarative: define <em>what</em> you want, not <em>how</em> to build it.</p>
</li>
<li>
<p>Reproducible: get the same result every time.</p>
</li>
</ul>
<hr>
<h2>🚀 Nix Basics</h2>
<ul>
<li>
<p>Nix uses <strong>expressions</strong> to describe values.</p>
</li>
<li>
<p>The main data types are:</p>
<ul>
<li>
<p>Numbers</p>
</li>
<li>
<p>Strings</p>
</li>
<li>
<p>Lists (like arrays)</p>
</li>
<li>
<p>Attribute sets (like dictionaries/maps)</p>
</li>
<li>
<p>Functions</p>
</li>
<li>
<p>Paths</p>
</li>
<li>
<p>Booleans (<code inline="">true</code>, <code inline="">false</code>)</p>
</li>
<li>
<p>Null (<code inline="">null</code>)</p>
</li>
</ul>
</li>
</ul>
<p><strong>Example Nix expression:</strong></p>
<pre><code class="language-nix">let
  name = "world";
in
  "Hello, ${name}!"
</code></pre>
<p>This will evaluate to:<br>
<code inline="">"Hello, world!"</code></p>
<hr>
<h2>🔧 Nix Built-ins Overview</h2>
<p><strong>Built-ins</strong> are standard functions and constants available everywhere in Nix.<br>
They are accessible via the special <code inline="">builtins</code> variable.</p>
<ul>
<li>
<p>Example: <code inline="">builtins.add 1 2</code> results in <code inline="">3</code></p>
</li>
<li>
<p>Most are also available as top-level functions.</p>
</li>
</ul>
<hr>
<h2>🔥 Most Common Built-ins</h2>
<p>Let’s walk through the most useful built-ins, with icons and clear examples!</p>
<hr>
<h3>1. abort, throw, and error handling 🛑</h3>
<ul>
<li>
<p><strong><code inline="">abort s</code></strong><br>
Stops evaluation and prints error message <code inline="">s</code>.</p>
<pre><code class="language-nix">abort "Something went wrong!"
</code></pre>
</li>
<li>
<p><strong><code inline="">throw s</code></strong><br>
Like <code inline="">abort</code>, but errors may be silently ignored in some contexts.</p>
<pre><code class="language-nix">throw "This will stop execution"
</code></pre>
</li>
</ul>
<hr>
<h3>2. Simple math: add, sub, mul, div ➕➖✖️➗</h3>
<ul>
<li>
<p><strong><code inline="">add e1 e2</code></strong> – Addition</p>
<pre><code class="language-nix">builtins.add 2 3   # 5
</code></pre>
</li>
<li>
<p><strong><code inline="">sub e1 e2</code></strong> – Subtraction</p>
<pre><code class="language-nix">builtins.sub 10 4  # 6
</code></pre>
</li>
<li>
<p><strong><code inline="">mul e1 e2</code></strong> – Multiplication</p>
<pre><code class="language-nix">builtins.mul 6 7   # 42
</code></pre>
</li>
<li>
<p><strong><code inline="">div e1 e2</code></strong> – Division</p>
<pre><code class="language-nix">builtins.div 10 2  # 5
</code></pre>
</li>
</ul>
<hr>
<h3>3. Working with lists 📋</h3>
<ul>
<li>
<p><strong><code inline="">all pred list</code></strong> – True if <em>every</em> element matches the function <code inline="">pred</code></p>
<pre><code class="language-nix">builtins.all (x: x &gt; 0) [1 2 3]    # true
</code></pre>
</li>
<li>
<p><strong><code inline="">any pred list</code></strong> – True if <em>at least one</em> element matches</p>
<pre><code class="language-nix">builtins.any (x: x == 2) [1 2 3]   # true
</code></pre>
</li>
<li>
<p><strong><code inline="">map f list</code></strong> – Apply function <code inline="">f</code> to every element</p>
<pre><code class="language-nix">map (x: x * 2) [1 2 3]  # [2 4 6]
</code></pre>
</li>
<li>
<p><strong><code inline="">filter f list</code></strong> – Keep only elements for which <code inline="">f</code> returns true</p>
<pre><code class="language-nix">builtins.filter (x: x &lt; 3) [1 2 3 4]  # [1 2]
</code></pre>
</li>
<li>
<p><strong><code inline="">concatLists lists</code></strong> – Merge lists of lists into one</p>
<pre><code class="language-nix">builtins.concatLists [[1 2] [3 4]]   # [1 2 3 4]
</code></pre>
</li>
</ul>
<hr>
<h3>4. Working with attribute sets 🔑</h3>
<ul>
<li>
<p><strong>Attribute sets</strong> are like maps/dictionaries:</p>
<pre><code class="language-nix">{ name = "Alice"; age = 30; }
</code></pre>
</li>
<li>
<p><strong><code inline="">attrNames set</code></strong> – List of keys, sorted</p>
<pre><code class="language-nix">builtins.attrNames { a = 1; z = 2; }  # [ "a" "z" ]
</code></pre>
</li>
<li>
<p><strong><code inline="">attrValues set</code></strong> – List of values, sorted by key</p>
<pre><code class="language-nix">builtins.attrValues { a = 1; z = 2; } # [ 1 2 ]
</code></pre>
</li>
<li>
<p><strong><code inline="">hasAttr s set</code></strong> – Does set contain attribute <code inline="">s</code>?</p>
<pre><code class="language-nix">builtins.hasAttr "age" { name = "Bob"; age = 22; } # true
</code></pre>
</li>
<li>
<p><strong><code inline="">removeAttrs set list</code></strong> – Remove attributes</p>
<pre><code class="language-nix">builtins.removeAttrs { a = 1; b = 2; } [ "a" ]  # { b = 2; }
</code></pre>
</li>
<li>
<p><strong><code inline="">mapAttrs f set</code></strong> – Apply function to each key-value pair</p>
<pre><code class="language-nix">builtins.mapAttrs (name: val: val * 10) { a = 1; b = 2; } # { a = 10; b = 20; }
</code></pre>
</li>
</ul>
<hr>
<h3>5. Strings and paths 📁</h3>
<ul>
<li>
<p><strong><code inline="">baseNameOf x</code></strong> – Last part of a path or string</p>
<pre><code class="language-nix">builtins.baseNameOf "/etc/hosts"   # "hosts"
</code></pre>
</li>
<li>
<p><strong><code inline="">dirOf s</code></strong> – Directory part of a path</p>
<pre><code class="language-nix">builtins.dirOf "/etc/hosts"        # "/etc"
</code></pre>
</li>
<li>
<p><strong><code inline="">concatStringsSep sep list</code></strong> – Join strings with separator</p>
<pre><code class="language-nix">builtins.concatStringsSep ":" ["/usr" "bin" "env"]  # "/usr:bin:env"
</code></pre>
</li>
<li>
<p><strong><code inline="">toString e</code></strong> – Convert to string (works for paths, ints, lists, etc)</p>
<pre><code class="language-nix">builtins.toString 42       # "42"
builtins.toString /etc     # "/etc"
</code></pre>
</li>
</ul>
<hr>
<h3>6. Importing other files 📦</h3>
<ul>
<li>
<p><strong><code inline="">import path</code></strong> – Loads and evaluates a Nix file.</p>
<pre><code class="language-nix">import ./otherfile.nix
</code></pre>
</li>
</ul>
<hr>
<h2>🌟 Examples</h2>
<h3>Example 1: Hello World</h3>
<pre><code class="language-nix">let
  name = "Nix";
in
  "Hello, ${name}!"
</code></pre>
<h3>Example 2: Define and filter a list</h3>
<pre><code class="language-nix">let
  nums = [ 1 2 3 4 5 ];
in
  builtins.filter (x: x % 2 == 0) nums
# Result: [ 2 4 ]
</code></pre>
<h3>Example 3: Using attr sets and mapAttrs</h3>
<pre><code class="language-nix">let
  people = { alice = 20; bob = 25; };
  addTen = name: age: age + 10;
in
  builtins.mapAttrs addTen people
# Result: { alice = 30; bob = 35; }
</code></pre>
<h3>Example 4: Importing and using another file</h3>
<p>Suppose you have a file called <code inline="">greet.nix</code>:</p>
<p><strong>greet.nix</strong></p>
<pre><code class="language-nix">name: "Hi, ${name}!"
</code></pre>
<p>You can use it like this:</p>
<pre><code class="language-nix">(import ./greet.nix) "Nix"
# Result: "Hi, Nix!"
</code></pre>
<hr>
<h2>📝 Glossary of Terms (Built-ins)</h2>

Built-in | Description | Example
-- | -- | --
abort s | Abort evaluation, show error | abort "fail!"
add e1 e2 | Add numbers | add 1 2 → 3
all pred list | True if all match | all (x: x>0) [1 2]
any pred list | True if any match | any (x: x==2) [1 2]
attrNames set | Get keys of set | attrNames {a=1;} → [ "a" ]
attrValues set | Get values | attrValues {a=1;} → [ 1 ]
baseNameOf x | Last part of path | baseNameOf "/a/b" → "b"
bitAnd e1 e2 | Bitwise AND | bitAnd 3 2 → 2
catAttrs attr list | Collect attr from list of sets | catAttrs "a" [{a=1;}{a=2;}] → [1 2]
ceil double | Round up | ceil 1.2 → 2
concatLists lists | Flatten list of lists | concatLists [[1][2]] → [1 2]
concatStringsSep sep list | Join strings | concatStringsSep "," ["a" "b"] → "a,b"
div e1 e2 | Division | div 10 2 → 5
filter pred list | Filter list | filter (x: x<2) [1 2] → [1]
hasAttr s set | Does set have key | hasAttr "a" {a=1;} → true
import path | Load another nix file | import ./file.nix
isList e | Is it a list? | isList [1] → true
isAttrs e | Is it an attr set? | isAttrs {a=1;} → true
length e | Length of list | length [1 2] → 2
map f list | Map over list | map (x: x+1) [1 2] → [2 3]
mapAttrs f set | Map over set | mapAttrs (n:v: v*2) {a=1;} → {a=2;}
removeAttrs set list | Remove keys | removeAttrs {a=1; b=2;} ["a"] → {b=2;}
sub e1 e2 | Subtract numbers | sub 5 2 → 3
toString e | Convert to string | toString /etc → "/etc"
true / false | Boolean values | true
null | Null value | null


<hr>
<h2>🔗 Helpful Links</h2>
<ul>
<li>
<p><a href="https://nixos.org/guides/nix-pills/">Nix Pills: An introduction to the Nix ecosystem</a></p>
</li>
<li>
<p><a href="https://nixos.org/manual/nix/stable/">Nix Manual</a></p>
</li>
<li>
<p><a href="https://nixos.wiki/wiki/Nix_Expression_Language">NixOS Wiki</a></p>
</li>
</ul>
<hr>
<h2>🎉 Congratulations!</h2>
<p>You’ve learned the basics of the Nix language, how to use common built-ins, and seen real code examples.<br>
Start experimenting by writing small Nix files and exploring what each built-in does.<br>
If you get stuck, remember you can always check the <a href="https://nixos.org/manual/nix/stable/">Nix manual</a> or <a href="https://discourse.nixos.org/">ask the community</a>.</p>
<hr>
<p>Let me know if you want to go deeper or need more examples on any function or real-world scenarios!</p></body></html>Certainly! Below is a **comprehensive and beginner-friendly Nix Language Tutorial** based on your content and requirements.
It is organized with:

* **Table of Contents** (with emojis/icons)
* **Section titles and subtitles**
* **Clear explanations**
* **Example code snippets**
* **Simplified language**
* **Glossary of common Nix built-ins**

---

# 🦄 Nix Language Tutorial

Welcome to your first steps in Nix! This guide covers essential **built-in functions** and concepts, with simple explanations and real examples. Whether you’re building packages, writing configuration, or scripting, this is for you.

---

## 📚 Table of Contents

1. [[What is Nix?](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#what-is-nix)](#what-is-nix)
2. [[Nix Basics](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#nix-basics)](#nix-basics)
3. [[Nix Built-ins Overview](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#nix-built-ins-overview)](#nix-built-ins-overview)
4. [[Most Common Built-ins](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#most-common-built-ins)](#most-common-built-ins)

   * [[abort, throw, and error handling](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#1-abort-throw-and-error-handling-%F0%9F%9B%91)](#1-abort-throw-and-error-handling-🛑)
   * [[Simple math: add, sub, mul, div](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#2-simple-math-add-sub-mul-div-%E2%9E%95%E2%9E%96%E2%9C%96%EF%B8%8F%E2%9E%97)](#2-simple-math-add-sub-mul-div-➕➖✖️➗)
   * [[Working with lists](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#3-working-with-lists-%F0%9F%93%8B)](#3-working-with-lists-📋)
   * [[Working with attribute sets](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#4-working-with-attribute-sets-%F0%9F%94%91)](#4-working-with-attribute-sets-🔑)
   * [[Strings and paths](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#5-strings-and-paths-%F0%9F%93%81)](#5-strings-and-paths-📁)
   * [[Importing other files](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#6-importing-other-files-%F0%9F%93%A6)](#6-importing-other-files-📦)
5. [[Examples](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#examples-%F0%9F%8C%9F)](#examples-🌟)
6. [[Glossary of Terms (Built-ins)](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#glossary-of-terms-built-ins-%F0%9F%93%9D)](#glossary-of-terms-built-ins-📝)
7. [[Helpful Links](https://chatgpt.com/c/68388ab3-00bc-8012-834b-17d19d261ef2#helpful-links-%F0%9F%94%97)](#helpful-links-🔗)

---

## 🧊 What is Nix?

**Nix** is a unique language designed for *declarative* package management and configuration.
It powers [[NixOS](https://nixos.org/)](https://nixos.org/) but can be used on any Linux or macOS system.

Key features:

* Purely functional: outputs depend *only* on inputs.
* Declarative: define *what* you want, not *how* to build it.
* Reproducible: get the same result every time.

---

## 🚀 Nix Basics

* Nix uses **expressions** to describe values.
* The main data types are:

  * Numbers
  * Strings
  * Lists (like arrays)
  * Attribute sets (like dictionaries/maps)
  * Functions
  * Paths
  * Booleans (`true`, `false`)
  * Null (`null`)

**Example Nix expression:**

```nix
let
  name = "world";
in
  "Hello, ${name}!"
```

This will evaluate to:
`"Hello, world!"`

---

## 🔧 Nix Built-ins Overview

**Built-ins** are standard functions and constants available everywhere in Nix.
They are accessible via the special `builtins` variable.

* Example: `builtins.add 1 2` results in `3`
* Most are also available as top-level functions.

---

## 🔥 Most Common Built-ins

Let’s walk through the most useful built-ins, with icons and clear examples!

---

### 1. abort, throw, and error handling 🛑

* **`abort s`**
  Stops evaluation and prints error message `s`.

  ```nix
  abort "Something went wrong!"
  ```
* **`throw s`**
  Like `abort`, but errors may be silently ignored in some contexts.

  ```nix
  throw "This will stop execution"
  ```

---

### 2. Simple math: add, sub, mul, div ➕➖✖️➗

* **`add e1 e2`** – Addition

  ```nix
  builtins.add 2 3   # 5
  ```
* **`sub e1 e2`** – Subtraction

  ```nix
  builtins.sub 10 4  # 6
  ```
* **`mul e1 e2`** – Multiplication

  ```nix
  builtins.mul 6 7   # 42
  ```
* **`div e1 e2`** – Division

  ```nix
  builtins.div 10 2  # 5
  ```

---

### 3. Working with lists 📋

* **`all pred list`** – True if *every* element matches the function `pred`

  ```nix
  builtins.all (x: x > 0) [1 2 3]    # true
  ```
* **`any pred list`** – True if *at least one* element matches

  ```nix
  builtins.any (x: x == 2) [1 2 3]   # true
  ```
* **`map f list`** – Apply function `f` to every element

  ```nix
  map (x: x * 2) [1 2 3]  # [2 4 6]
  ```
* **`filter f list`** – Keep only elements for which `f` returns true

  ```nix
  builtins.filter (x: x < 3) [1 2 3 4]  # [1 2]
  ```
* **`concatLists lists`** – Merge lists of lists into one

  ```nix
  builtins.concatLists [[1 2] [3 4]]   # [1 2 3 4]
  ```

---

### 4. Working with attribute sets 🔑

* **Attribute sets** are like maps/dictionaries:

  ```nix
  { name = "Alice"; age = 30; }
  ```
* **`attrNames set`** – List of keys, sorted

  ```nix
  builtins.attrNames { a = 1; z = 2; }  # [ "a" "z" ]
  ```
* **`attrValues set`** – List of values, sorted by key

  ```nix
  builtins.attrValues { a = 1; z = 2; } # [ 1 2 ]
  ```
* **`hasAttr s set`** – Does set contain attribute `s`?

  ```nix
  builtins.hasAttr "age" { name = "Bob"; age = 22; } # true
  ```
* **`removeAttrs set list`** – Remove attributes

  ```nix
  builtins.removeAttrs { a = 1; b = 2; } [ "a" ]  # { b = 2; }
  ```
* **`mapAttrs f set`** – Apply function to each key-value pair

  ```nix
  builtins.mapAttrs (name: val: val * 10) { a = 1; b = 2; } # { a = 10; b = 20; }
  ```

---

### 5. Strings and paths 📁

* **`baseNameOf x`** – Last part of a path or string

  ```nix
  builtins.baseNameOf "/etc/hosts"   # "hosts"
  ```
* **`dirOf s`** – Directory part of a path

  ```nix
  builtins.dirOf "/etc/hosts"        # "/etc"
  ```
* **`concatStringsSep sep list`** – Join strings with separator

  ```nix
  builtins.concatStringsSep ":" ["/usr" "bin" "env"]  # "/usr:bin:env"
  ```
* **`toString e`** – Convert to string (works for paths, ints, lists, etc)

  ```nix
  builtins.toString 42       # "42"
  builtins.toString /etc     # "/etc"
  ```

---

### 6. Importing other files 📦

* **`import path`** – Loads and evaluates a Nix file.

  ```nix
  import ./otherfile.nix
  ```

---

## 🌟 Examples

### Example 1: Hello World

```nix
let
  name = "Nix";
in
  "Hello, ${name}!"
```

### Example 2: Define and filter a list

```nix
let
  nums = [ 1 2 3 4 5 ];
in
  builtins.filter (x: x % 2 == 0) nums
# Result: [ 2 4 ]
```

### Example 3: Using attr sets and mapAttrs

```nix
let
  people = { alice = 20; bob = 25; };
  addTen = name: age: age + 10;
in
  builtins.mapAttrs addTen people
# Result: { alice = 30; bob = 35; }
```

### Example 4: Importing and using another file

Suppose you have a file called `greet.nix`:

**greet.nix**

```nix
name: "Hi, ${name}!"
```

You can use it like this:

```nix
(import ./greet.nix) "Nix"
# Result: "Hi, Nix!"
```

---

## 📝 Glossary of Terms (Built-ins)

| Built-in                    | Description                    | Example                                    |
| --------------------------- | ------------------------------ | ------------------------------------------ |
| `abort s`                   | Abort evaluation, show error   | `abort "fail!"`                            |
| `add e1 e2`                 | Add numbers                    | `add 1 2` → 3                              |
| `all pred list`             | True if all match              | `all (x: x>0) [1 2]`                       |
| `any pred list`             | True if any match              | `any (x: x==2) [1 2]`                      |
| `attrNames set`             | Get keys of set                | `attrNames {a=1;}` → `[ "a" ]`             |
| `attrValues set`            | Get values                     | `attrValues {a=1;}` → `[ 1 ]`              |
| `baseNameOf x`              | Last part of path              | `baseNameOf "/a/b"` → `"b"`                |
| `bitAnd e1 e2`              | Bitwise AND                    | `bitAnd 3 2` → 2                           |
| `catAttrs attr list`        | Collect attr from list of sets | `catAttrs "a" [{a=1;}{a=2;}]` → `[1 2]`    |
| `ceil double`               | Round up                       | `ceil 1.2` → 2                             |
| `concatLists lists`         | Flatten list of lists          | `concatLists [[1][2]]` → `[1 2]`           |
| `concatStringsSep sep list` | Join strings                   | `concatStringsSep "," ["a" "b"]` → `"a,b"` |
| `div e1 e2`                 | Division                       | `div 10 2` → 5                             |
| `filter pred list`          | Filter list                    | `filter (x: x<2) [1 2]` → `[1]`            |
| `hasAttr s set`             | Does set have key              | `hasAttr "a" {a=1;}` → `true`              |
| `import path`               | Load another nix file          | `import ./file.nix`                        |
| `isList e`                  | Is it a list?                  | `isList [1]` → `true`                      |
| `isAttrs e`                 | Is it an attr set?             | `isAttrs {a=1;}` → `true`                  |
| `length e`                  | Length of list                 | `length [1 2]` → `2`                       |
| `map f list`                | Map over list                  | `map (x: x+1) [1 2]` → `[2 3]`             |
| `mapAttrs f set`            | Map over set                   | `mapAttrs (n:v: v*2) {a=1;}` → `{a=2;}`    |
| `removeAttrs set list`      | Remove keys                    | `removeAttrs {a=1; b=2;} ["a"]` → `{b=2;}` |
| `sub e1 e2`                 | Subtract numbers               | `sub 5 2` → 3                              |
| `toString e`                | Convert to string              | `toString /etc` → `"/etc"`                 |
| `true` / `false`            | Boolean values                 | `true`                                     |
| `null`                      | Null value                     | `null`                                     |

---

## 🔗 Helpful Links

* [[Nix Pills: An introduction to the Nix ecosystem](https://nixos.org/guides/nix-pills/)](https://nixos.org/guides/nix-pills/)
* [[Nix Manual](https://nixos.org/manual/nix/stable/)](https://nixos.org/manual/nix/stable/)
* [[NixOS Wiki](https://nixos.wiki/wiki/Nix_Expression_Language)](https://nixos.wiki/wiki/Nix_Expression_Language)

---

## 🎉 Congratulations!

You’ve learned the basics of the Nix language, how to use common built-ins, and seen real code examples.
Start experimenting by writing small Nix files and exploring what each built-in does.
If you get stuck, remember you can always check the [[Nix manual](https://nixos.org/manual/nix/stable/)](https://nixos.org/manual/nix/stable/) or [[ask the community](https://discourse.nixos.org/)](https://discourse.nixos.org/).

---