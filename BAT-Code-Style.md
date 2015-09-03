Automatic formatting with astyle
====================

Manual invokation
-----------------

Install [`astyle`](http://sourceforge.net/projects/astyle/files/) >= 2.5, then run
```sh
make format
```
to automatically apply some rules and guide lines. However, `astyle` is not perfect, so please read on for rules to remember while coding.

Pre-commit hook
---------------

This is a client-side hook, so every time you make a new clone of the repo, the following steps have to be repeated.
```sh
cd .git/hooks/
ln -s ../../tools/pre-commit-hook.sh pre-commit
```
From now on, every commit that changes a `C++` source file is rejected if `astyle` applied to that file induces a reformatting. To make life easy, grow a habit of running `make format` before you commit. Never forget to review your changes before you commit.

Style rules
===========

* prefer `const TYPE&` over `TYPE const&`. Same for `const*`
* No spaces around `->`, write `pointer->function()`

* Commas go on the end of the line, e.g.

  ```cpp
  Constructor::Constructor(...)
      : field1(...), 
        field2(...)
  {
  }
  ```

* No space before `,` , `;` and `:`, one space after:

  ```cpp
  class A: public B, public C
  {
      ...
  };
  ```

* No trailing whitespace at the end of a line

* Every file ends with a single newline.

* One space after `if`, `for`, `while` etc. 

 ```cpp
 if (x > 0)
 ```

* No whitespace after `(`, `{`, `[`, `<` and before `)`, `}`, `]`, `>`, except to structure deeply nested expression:
```cpp
bar(foo( ((a || b) && c) && (d || e) ))
```
* Use `&&` and `||` rather than `and`, `or`

