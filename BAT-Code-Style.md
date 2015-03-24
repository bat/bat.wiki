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

* For further code formatting, use

  ```sh
  astyle --options=tools/astylerc --recursive "*.cxx" "*.h" "*.C"
  ```
