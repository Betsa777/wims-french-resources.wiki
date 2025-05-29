> **Learn how to try out Nix code—*interactively, with files, online, and more!*
> This guide is hands-on, practical, and works for any code sample you find.**

---

## 📋 Table of Contents

1. [Using the Nix REPL](#1-using-the-nix-repl-💻)
2. [Testing Code in Files (`nix eval` & `nix-instantiate`)](#2-testing-code-in-files-📂)
3. [Playing Online: Nix Playground](#3-playing-online-nix-playground-🌐)
4. [Building Derivations and Packages](#4-building-derivations-and-packages-🏗️)
5. [Testing Nix Shells and Environments](#5-testing-nix-shells-and-environments-🐚)
6. [Pro Tips](#6-pro-tips-💡)
7. [Summary Table](#7-summary-table-📊)
8. [Glossary](#8-glossary-📚)
9. [Need More Help?](#9-need-more-help-❓)

---

## 1. Using the Nix REPL 💻

The **Nix REPL** is the fastest way to test Nix expressions, functions, and data.

* **Start the REPL:**

  ```sh
  nix repl
  ```
* **Try expressions:**

  ```nix
  nix-repl> let x = 2; in x + 3
  5
  ```
* **Check types or builtins:**

  ```nix
  nix-repl> builtins.isList [1 2 3]
  true
  ```

> *Use the REPL for:*
>
> * Exploring syntax
> * Quick checks
> * Understanding built-in functions

---

## 2. Testing Code in Files 📂

For anything more than a quick one-liner (functions, sets, derivations), write it in a `.nix` file and evaluate it.

### **A. With `nix-instantiate`**

1. **Create `test.nix`:**

   ```nix
   let x = 10; in x * 2
   ```
2. **Run:**

   ```sh
   nix-instantiate --eval test.nix
   # Output: 20
   ```

   Add `--json` for JSON output, or `--strict` for strict evaluation.

### **B. With `nix eval` (Preferred for Nix 2.x and newer)**

* **Evaluate a file:**

  ```sh
  nix eval --file test.nix
  ```
* **Run a one-liner:**

  ```sh
  nix eval --expr 'let a = 5; in a * 3'
  # Output: 15
  ```

---

## 3. Playing Online: Nix Playground 🌐

* Visit [https://play.nix.dev/](https://play.nix.dev/)
* Paste code from any tutorial
* Click **"Evaluate"** and view results instantly

> No install needed—perfect for beginners or sharing code!

---

## 4. Building Derivations and Packages 🏗️

If your tutorial uses `derivation` or `stdenv.mkDerivation`:

1. **Create `hello.nix`:**

   ```nix
   derivation {
     name = "hello";
     system = builtins.currentSystem;
     builder = "/bin/sh";
     args = [ "-c" "echo Hello > $out" ];
   }
   ```
2. **Build:**

   ```sh
   nix-build hello.nix
   # Symlink `result` points to the build output
   ```
3. **Check output:**

   ```sh
   cat result
   # Should print "Hello"
   ```

---

## 5. Testing Nix Shells and Environments 🐚

For `shell.nix` or `flake.nix` environments:

1. **Create `shell.nix`:**

   ```nix
   { pkgs ? import <nixpkgs> {} }:
   pkgs.mkShell {
     buildInputs = [ pkgs.curl pkgs.git ];
   }
   ```
2. **Enter the shell:**

   ```sh
   nix-shell
   # curl and git are now available in your shell!
   ```

---

## 6. Pro Tips 💡

* Run `nix repl '<nixpkgs>'` for full access to the Nix Packages library.
* Use `import ./file.nix` to load other files in REPL or files.
* Use [Nix Pills](https://nixos.org/guides/nix-pills/) for step-by-step guided practice.
* Try multi-line and `let ... in ...` everywhere, including in the REPL.

---

## 7. Summary Table 📊

| Task                 | Tool/Command                          | Best For                |
| -------------------- | ------------------------------------- | ----------------------- |
| Quick checks / eval  | `nix repl`                            | Explore expressions     |
| Evaluate file        | `nix eval --file test.nix`            | File-based code         |
| Run one-liner        | `nix eval --expr 'expr'`              | Fast checks             |
| Build derivation     | `nix-build file.nix`                  | Build outputs           |
| Online playground    | [play.nix.dev](https://play.nix.dev/) | No local install needed |
| Test dev env / shell | `nix-shell` (with `shell.nix`)        | Custom dev environments |

---

## 8. Glossary 📚

| Term                | Meaning                                                                   |
| ------------------- | ------------------------------------------------------------------------- |
| **REPL**            | Interactive Read-Eval-Print Loop—try out code live                        |
| **Derivation**      | A build recipe for the Nix store (result of `derivation` or mkDerivation) |
| **Nix Shell**       | Temporary environment with specific packages (using `shell.nix`)          |
| **nix-instantiate** | Evaluates Nix expressions, mainly for legacy/testing                      |
| **nix eval**        | Modern tool for evaluating Nix expressions or files                       |
| **Nixpkgs**         | The official package set for Nix                                          |
| **Flake**           | Standardized project definition file (experimental feature)               |

---

## 9. Need More Help? ❓

* Try code at [play.nix.dev](https://play.nix.dev/).
* Have a tutorial snippet you’re stuck on?
  👉 **Paste it here and I’ll walk you through testing it—step by step!**
* See also: [Nix Manual](https://nixos.org/manual/nix/stable), [NixOS Wiki](https://nixos.wiki/)

---

