## Directories

### Location

| method | example | result |
| --- | --- | --- |
| pwd | Dir.pwd | "/Users/Jim" |
| chdir | Dir.chdir("Workspace") | 0 if exists; otherwise raises exception |

### Create, Rename, Delete

| method | example | result | comment |
| --- | --- | --- | --- |
| mkdir | Dir.mkdir("new_dir") | 0 if success | creates subdir in current directory |
| delete | Dir.delete("empty_dir" ) | 0 if success | removes empty subdir from current directory |
| delete | Dir.delete("non_empty_dir") | ERROR | error occurs when directory is not empty |

### Listing files

| method | example | result | comment |
| --- | --- | --- | --- |
| entries | Dir.entries(".") | [".", "..", "my_file.txt", "my_subdir"] | array of directories and files in current directory |
| foreach | Dir.foreach(".") { |e| do_something } | _output of do_something_ | used to iterate over the results of entries |


## Files

**References:**
* [File documentation](https://ruby-doc.org/core-3.0.0/File.html) (v3.0)
* [understanding-ruby-and-os-i-o-buffering](http://stackoverflow.com/questions/6701103/understanding-ruby-and-os-i-o-buffering) (stackoverflow)

### Opening/Closing Files

#### Modes for creating/opening files

| mode | affect | comments |
| --- | --- | --- |
| r | read from the start | file must exist
| w | write from the start | if file exists, will be wiped clean before writing
| a | append/write from end | starts writing at the end of the file
| r+ | read and write | does NOT wipe clean if file exists
| w+ | read and write | if file exists, will be wiped clean before reading and writing
| a+ | read and write | by default, appends writes to end

#### Open/Close example

```
myfile = File.new('testfile.txt','w');  # created as soon as this command is executed
myfile.close
 
File.open('testfile.txt','r') do |file|
  # read data from the file
end
```

### Reading

```
# contents of testfile.txt before open
Ruby
programming is fun
 
myfile = File.open('testfile.txt','r')
myfile.gets         # returns "Ruby\n"              -- without chomp, trailing \n remains
myfile.gets.chomp   # returns "programming is fun"  -- chomp removes trailing \n
myfile.gets.chomp   # ERROR gets at end of file returns nil and chomp can't operate on nil
myfile.close
 
myfile = File.open('testfile.txt','r')
myfile.read(2)      # returns "Ru" because it only reads 2 characters
myfile.read(6)      # returns "by\npro" because reads next 6 characters including \n of each line
myfile.close
 
# process all lines in loop
File.open('testfile.txt','r') do |file|
  while line = file.gets
    puts "** " + line.chomp.reverse + " **"
  end
end
 
# if you know you want to read every line,
# each_line will be easier
File.open('file1.txt', 'r') do |file|
  file.each_line {|line| puts line.upcase }
end
```

### Writing

```
myfile = File.new('testfile.txt','w');  # will wipe clean if it already exists
myfile.puts "Ruby"             # puts adds \n at end    returns nil
myfile.print "programming"     # print does not add \n  returns nil
myfile.write " is "            # write does not add \n  returns # of chars written
myfile << "fun"                # same as write          returns file object
myfile.close                   # output to file happens at close
 
# contents of testfile.txt after close
Ruby
programming is fun
```

Flushing contents to disk:
```
myfile.flush      # flush buffers from Ruby to OS
myfile.fsync      # flush buffers from Ruby to OS and from OS to physical file
myfile.close      # flush buffers from Ruby to OS and from OS to physical file and close file
```

### Rename, Delete, and Copy Files

#### Renaming

```
File.rename('old_name.txt','new_name.txt')
 
require 'fileutils'
FileUtils.move('old_name.txt','new_name.txt')
FileUtils.mv('old_name.txt','new_name.txt')
```

#### Deleting

```
File.delete('file_to_delete.txt')
File.unlink('file_to_delete.txt')   # same as delete
 
require 'fileutils'
FileUtils.remove('file_to_delete.txt')
FileUtils.rm('file_to_delete.txt')
```

#### Copying

```
# Not available from File class
 
require 'fileutils'
FileUtils.copy('existing_file.txt','copy_of_file.txt')
FileUtils.cp('existing_file.txt','copy_of_file.txt')
```

### Changing Position with File Pointer

#### Getting current position

```
# contents of testfile.txt before open
Ruby
programming is fun
 
myfile = File.open('testfile.txt','r')
myfile.pos          # returns 0
myfile.read(2)      # returns "Ru" because it only reads 2 characters
myfile.pos          # returns 2
myfile.read(6)      # returns "by\npro" because reads next 6 characters including \n of each line
myfile.pos          # returns 8
myfile.gets.chomp   # returns "gramming is fun"
myfile.pos          # returns 23
myfile.close
```

#### Setting position

**WARNING: Do not set pos beyond the end of the file. It will insert a bunch of nil characters in the file if you write beyond the end of the file.**

```
# contents of testfile.txt before open
Ruby
programming is fun
 
myfile = File.open('testfile.txt','r')
myfile.pos          # returns 0
myfile.read(8)      # returns "Ruby\npro" because it reads first 8 characters
myfile.pos          # returns 8
myfile.pos -= 3     # returns 5 because the pointer backed up 3 characters
myfile.read(7)      # returns "program" because reads next 7 characters including \n of each line
myfile.pos          # returns 13
myfile.pos += 5     # returns 18 because the pointer jumps ahead 5 characters
myfile.gets.chomp   # returns "is fun"
myfile.pos          # returns 23
myfile.pos = 0      # returns 0 and pointer is back at start of file
myfile.close
```

#### Rewind to beginning

```
# contents of testfile.txt before open
Ruby
programming is fun
 
myfile = File.open('testfile.txt','r')
myfile.read(2)      # returns "Ru" because it only reads 2 characters
myfile.read(6)      # returns "by\npro" because reads next 6 characters including \n of each line
myfile.gets.chomp   # returns "gramming is fun"
myfile.pos          # returns 23
 
myfile.rewind
myfile.pos          # returns 0
 
myfile.close
```

## Interactive IO

### Input

```
>> gets
Hello
=> "Hello\n" 

>> gets.chomp
Hello
=> "Hello"
```

### Output

```
>> puts "Hello"   # outputs a string with a line return
Hello
=> nil

>> print "Hello"  # outputs a string with no line return
Hello=>nil
```

