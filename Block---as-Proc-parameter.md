This demonstrates how to use a Proc call in a method by receiving the passed in code block as a Proc parameter.

**Characteristics**

When receiving a code block as a parameter passed in by address, the type of the parameter is Proc.
The Proc parameter is also referred to as an anonymous function.
Only one block can be passed to a function using Proc parameter for execution.


**Examples** 

defining a simple method that takes a anonymous function

```
> def my_run_proc(&b)
>   # block code passed in the &b variable is of class Proc
>   # b.call causes passed in code between do and end OR { and } to run
>   b.call
> end
>
> # call method my_run_proc
> # my_run_proc method b.call runs code between do and end of call to my_run_proc
> my_run_proc do
>   puts "Hello world"
> end
Hello world
 => nil
>
> # call method my_run_proc
> # my_run_proc method b.call runs code between { and } of call to my_run_proc 
> my_run_proc { puts "Goodbye world" } 
Goodbye world
 => nil
>
> # call method my_run_proc without passing in an anonymous function
> # my_run_proc method b.call produces an error because b is nil when no block passed in
> my_run_proc
NoMethodError: undefined method `call' for nil:NilClass
```

same simple method with a check to prevent an error if the user calls it without an anonymous function

```
> def my_run_proc(&b)
>   # b.call causes passed in code between do and end OR { and } to run
>   b.call if b
> end
> 
> # call method my_run_proc without passing in an anonymous function
> # my_run_proc method b.call doesn't execute
> my_run_proc
> # nothing happens because nothing executes
```

b.call passing parameter to the anonymous function

```
> def my_run_proc(&b)
>   # b.call causes passed in code between do and end OR { and } to run passing it a parameter
>   b.call "Jack" if b
>   b.call "Jill" if b
> end
> 
> # call method my_run_proc
> # my_run_proc method first b.call runs code between { and } of call to my_run_proc and passes it parameter 'Jack'
> # my_run_proc method second b.call runs code between { and } of call to my_run_proc and passes it parameter 'Jill'
> my_run_proc { |name| puts "Hello #{name}" }
Hello Jack
Hello Jill
 => nil  
```
