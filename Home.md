## Tools
### Debugging Tools
* [ByeBug](https://gist.github.com/elrayle/e88693f74d4f02803d54d75150e3bfad)
* [[Logs]]
* [[Pry]]

### Languages/Specifications
* [JSON](https://www.json.org/json-en.html) ([online linter](https://jsonlint.com/), [json api spec](https://jsonapi.org/format/))
* [RegEx](https://rubular.com/)
* [YAML](https://docs.ansible.com/ansible/YAMLSyntax.html) ([online linter](http://www.yamllint.com/))
* [Yardoc tags](https://rubydoc.info/gems/yard/file/docs/Tags.md#List_of_Available_Tags) ([cheatsheet](https://gist.github.com/phansch/db18a595d2f5f1ef16646af72fe1fb0e))

### More Tools
* [[Profiling Tools]]
* [[RSpec Testing]]
* [Rubocop](https://docs.rubocop.org/rubocop/1.29/index.html) (style guide) -- [Cops](https://docs.rubocop.org/rubocop/1.29/cops.html)
* [[RVM]] (dependency management)
* [[command line vs. irb vs. rails console]]

## Ruby

**References:**
* [Ruby Core Documentation](https://ruby-doc.org/core-3.1.2/) (v3.1)
* [Ruby Tutorials](https://www.tutorialspoint.com/ruby/ruby_overview.htm) (TutorialsPoint)

### Language Basics (v3.0)
* **Primitive Types** (e.g. [Integers](https://ruby-doc.org/core-3.0.0/Integer.html), [Floats](https://ruby-doc.org/core-3.0.0/Float.html), [Strings](https://ruby-doc.org/core-3.0.0/String.html), [Symbols](https://ruby-doc.org/core-3.0.0/Symbol.html), Booleans [True](https://ruby-doc.org/core-3.0.0/TrueClass.html) | [False](https://ruby-doc.org/core-3.0.0/FalseClass.html), Constants)
* **Data Structures** (e.g. [Arrays](https://ruby-doc.org/core-3.0.0/Array.html), [Hashes](https://ruby-doc.org/core-3.0.0/Hash.html), [Ranges](https://ruby-doc.org/core-3.0.0/Range.html))
* [Control Expressions](https://ruby-doc.org/core-3.0.0/doc/syntax/control_expressions_rdoc.html)
  * **Conditionals** (e.g. if, unless, case)
  * **Loops** (e.g. while, until, loop, repeat, when)
* **Iterators** (e.g. each, upto, downto, for, times, step) _NOTE: See method definitions on Primitives and Data structures._
  * **break** - **stops** the iteration
  * **next** - jump to start of iteration and use the **next value**
  * **redo** - jump to start of iteration and use the **same value**
  * **retry** - jump to start of iteration and use **first value**
* Directories and Files
  * [[File IO]]
  * [[Directory and File CRUD]]
  * [[Directory and File Information]]

### Advanced Concepts 
* [[Ruby Blocks, Procs, and Lambdas]]
* [[load vs. require vs. include]]

## Rails

### Basics
* [[rails - command line]]
* Active Record
  * [[Route::resource]]
  * [[CRUD Basics]]
  * [[Finding Records in Rails Models]]
* [[rake db]] (create, drop, reset, migrate, seed, etc.)
* [[Common ENV variables]]

### Advanced Concepts
* [[Prepend Class and Instance Methods]]
* [[Request and Response objects]]
* [[Gems and Engines]]

    


