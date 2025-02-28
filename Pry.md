Resources
Official Website for PRY
Excellent youtube video on debugging
GitHub for pry-byebug

 

## Usage

### Useful Commands

Start Pry console.
```
$ pry                           # start pry
$ pry -r ./config/environment   # start pry in the context of a rails app
```
 

Create some objects to work with. 
```
items = [1,2,3,4]
```


| Command   | Example  | Context  | Description  | Comments |
| --- | --- | --- | --- | --- |
| _    | `[1,2,3,4]` <br>`items = _` <br>`items   # => [1,2,3,4]` | command history               | Re-execute the previous command.  Can be used to assign the previously executed command's results to a variable.  (VERY HANDY)               | Does not include pry command like ls and cd. |
| cd | `cd items` | cd into an object (e.g. items) | Moves the context inside the specified object.  All commands executes now are the same as previously executing on the object.  For example... <br>`cd items` <br>`methods      # same as: items.methods` <br>`size         # same as: items.size` <br>`include?(1)  # same as: items.include?(1)` <br>`cd ..` <br><br>`cd items.first` <br>`methods` <br>`cd ..` | Used when going to perform multiple examinations on an object.  Can cd into sub-object and continue drilling down. 
| ls | `ls` <br>`ls items` <br>`ls --grep find` | current object or that of passed in object | List all methods and variables for the current object (in the case of cd into object first) or the passed in object (when using `ls items`) <br>With grep, lets you find methods that include the specific text. | 
| whereami | `whereami` | code | Show where you currently are in the execution               | 
| hist | `hist` <br>`hist --grep items` | commands               | Without the grep, it shows all commands executed in this session.  With grep, lets you find commands that include the specific text.               | 
| show-method | `show-method getItems` | current context | If the method is available in the current context for execution, shows the method code and location in files.  Typically used with `cd` first. </br>`cd items` <br>`show-method last` | NOTE: The core methods won't be shown unless you have pry-doc installed.
| methods | `methods` <br> `items.methods` | current object or the object on which it is invoked               | Shows list of symbols for the methods of this instance.  (single-column)               | See also class' list of methods.
| instance_variables | `instance_variables` <br>`items.instance_variables` | current object or the object on which it is invoked               |                              | 
| ls               | `ls Array#methods` | class or module | Shows list of methods for a class.  (multi-column) | See also object instance's list of methods.
| show-source               | show-source Array               | class or module               | Shows entire code for a class.               | 
| caller               | caller               | code context    | Shows entirety of current calling chain                             | 
| caller               | `caller.delete_if { \|y\| y.include? "/pry" }`  | code context  | Show current calling chain minus any pry specific methods
| .ls               | .ls               | OS               | list files in the file system               | The following OS commands can help when debugging working with files. 
| .cd               | .cd foo               | OS               | change to a new directory in the file system               | 
| .pwd               | .pwd               | OS               | present working directory in the file system               | 
































 

### Setting Breakpoints
#### Prior to running test...

Require pry at the top of the file to be debugged or top level file that others will get access to.  For example, put in spec_helper.rb to have pry available to all tests.
```
require 'pry'
```
 

At the location to be debugged, add the following statement.  The code will break into pry at that point.
```
binding.pry
```
 

#### Run to next binding point...
```
exit
continue      # (c shortcut) to continue execution to next breakpoint  (same effect as exit)
next          # (n shortcut) step over
step          # (s shortcut) step into
```
 

#### Dynamically while running test...

In pry
```
break SomeClass#run            # Break at the start of `SomeClass#run`.
break Foo#bar if baz?          # Break at `Foo#bar` only if `baz?`.
break app/models/user.rb:15    # Break at line 15 in user.rb.
break 14                       # Break at line 14 in the current file.

break --condition 4 x > 2      # Change condition on breakpoint #4 to 'x > 2'.
break --condition 3            # Remove the condition on breakpoint #3.

break --delete 5               # Delete breakpoint #5.
break --disable-all            # Disable all breakpoints.

break                          # List all breakpoints. (Same as `breakpoints`)
break --show 2                 # Show details about breakpoint #2.

break --help
```


### Installation


Via command line:
```
$ gem install pry
$ gem install pry-byebug
```
 

OR Install by adding to Gemfile:
```
gem pry-rails
gem pry-byebug
```
 

### Debugging Shortcuts

To be able to use debugging shortcuts with pry-byebug, you need to add .pryrc at your user root and put the following code in that file. (reference)
```
require "pry"
require "pry-byebug"
if defined?(PryByebug)
  Pry.commands.alias_command 'c', 'continue'
  Pry.commands.alias_command 's', 'step'
  Pry.commands.alias_command 'n', 'next'
  Pry.commands.alias_command 'f', 'finish'
end
binding.pry
```
