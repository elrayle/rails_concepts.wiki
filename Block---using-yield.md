This demonstrates how to use yield in a method to call a passed in code block.

## Characteristics

Only one block can be passed to a function using yield for execution.

Examples

defining a simple method that takes a code block

```
> def my_run_block
>   # yield causes passed in code between do and end OR { and } to run
>   yield
> end
>
> # call method my_run_block
> # my_run_block method yield runs code between do and end of call to my_run_block
> my_run_block do
>   puts "Hello world"
> end
Hello world
 => nil
>
> # call method my_run_block
> # my_run_block method yield runs code between { and } of call to my_run_block 
> my_run_block { puts "Goodbye world" } 
Goodbye world
 => nil
>
> # call method my_run_block without passing in a block
> # my_run_block method yield produces an error because no block was passed in
> my_run_block
LocalJumpError: no block given (yield)
```

same simple method with a check to prevent an error if the user calls it without a block
```
> def my_run_block
>   # yield causes passed in code between do and end OR { and } to run
>   yield if block_given?
> end
> 
> # call method my_run_block without passing in a block
> # my_run_block method yield doesn't execute
> my_run_block
> # nothing happens because nothing executes
```

yield passing parameter to block

```
> def my_run_block
>   # yield causes passed in code between do and end OR { and } to run passing it a parameter
>   yield "Jack"
>   yield "Jill"
> end
> 
> # call method my_run_block
> # my_run_block method first yield runs code between { and } of call to my_run_block and passes it parameter 'Jack'
> # my_run_block method second yield runs code between { and } of call to my_run_block and passes it parameter 'Jill'
> my_run_block { |name| puts "Hello #{name}" }
Hello Jack
Hello Jill
 => nil  
```