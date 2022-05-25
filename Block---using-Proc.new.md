This demonstrates how to use Proc.new to convert passed in code block to a Proc before calling.

**Characteristics**
Only one block can be passed to a function using Proc.new.call for execution.


**Examples**

defining a simple method that takes a code block

```
def my_run_block
  # Proc.new uses passed in code between do and end OR { and } to create the Proc
  # p.call executes the code block
  p = Proc.new
  p.call
end

# call method my_run_block
# my_run_block method p.call runs code between do and end of call to my_run_block
my_run_block do
  puts "Hello world"
end
# Hello world
# => nil

# call method my_run_block
# my_run_block method p.call runs code between { and } of call to my_run_block 
my_run_block { puts "Goodbye world" } 
# Goodbye world
# => nil

# call method my_run_block without passing in a block
# my_run_block method Proc.new produces an error because no block was passed in
my_run_block
# ArgumentError: tried to create Proc object without a block
```

same simple method with a check to prevent an error if the user calls it without a block

```
def my_run_block
  if block_given?
    # Proc.new uses passed in code between do and end OR { and } to create the Proc
    # p.call executes the code block
    p = Proc.new
    p.call
  end
end
 
# call method my_run_block without passing in a block
# my_run_block method Proc.new and p.call don't execute
my_run_block
# nothing happens because nothing executes
```

p.call passing parameter to block

```
def my_run_block
  if block_given?
    # Proc.new uses passed in code between do and end OR { and } to create the Proc
    # p.call executes the code block
    p = Proc.new
    p.call "Jack"
    p.call "Jill"
  end
end

# call method my_run_block
# my_run_block method first p.call runs code between { and } of call to my_run_block and passes it parameter 'Jack'
> # my_run_block method second p.call runs code between { and } of call to my_run_block and passes it parameter 'Jill'
> my_run_block { |name| puts "Hello #{name}" }
Hello Jack
Hello Jill
 => nil  
```
