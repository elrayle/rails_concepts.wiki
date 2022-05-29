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

