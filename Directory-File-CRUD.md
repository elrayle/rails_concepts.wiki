**References:**
* [FileUtils](https://docs.ruby-lang.org/en/master/FileUtils.html)
* [Dir](https://ruby-doc.org/core-3.0.0/Dir.html)
* [File](https://ruby-doc.org/core-3.0.0/File.html)

## Directory CRUD

### Create

```
Dir.pwd                              # /Users/Joe
Dir.mkdir("new_dir")                 # 0 - makes /Users/Joe
Dir.chdir("new_dir")                 # 0 - changes to /Users/Joe/new_dir
FileUtils.pwd                        # /Users/Joe/new_dir
FileUtils.mkdir(["dir1", "dir2"]     # ["dir1", "dir2"] - makes /Users/Joe/new_dir/dir1 and /Users/Joe/new_dir/dir2
FileUtils.mkdir_p("dir3/dir4")       # ["dir3/dir4"] - makes /Users/Joe/new_dir/dir3/dir4
```

### Read

```
Dir.entries(".")                     # [".", "..", "my_file.txt", "my_subdir"] - array of all files and directories in the current directory
Dir.foreach(".") {|e| do_something}  # used to iterate over the results of entries
Dir.pwd                              # /the/current/directory
FileUtils.pwd                        # /the/current/directory
```

### Update

```
FileUtils.mv("old_dir", "new_dir")   # 0 - renames old_dir to have name new_dir

Dir.cd("subdir")                     # 0 - changes current directory to subdir under the current directory before the cmd
FileUtils.cd("subdir")               # 0 - changes current directory to subdir under the current directory before the cmd

FileUtils.chmod("o+r", "subdir")     # ["subdir"] - adds read access for other users 

FileUtils.chown("new_user", "new_group", "subdir")   # updates the user and group owners of subdir
FileUtils.chown("new_user", nil, "subdir")           # updates only the user owner of subdir
FileUtils.chown(nil, "new_group", "subdir")          # updates only the group owner of subdir
```

### Delete

```
Dir.delete("empty_dir" )             #  0 - removes empty subdir from current directory
Dir.delete("non_empty_dir")          # SystemCallError - raises error when directory is not empty
```


## File CRUD

### Create

```
File.open('new_file.txt', 'w')
FileUtils.cp('existing_file.txt','copy_of_file.txt')
```

### Read

See [[File IO]]

### Update

```
File.rename('old_name.txt','new_name.txt')   # 0 - renames file old_name.txt to new_name.txt
FileUtils.mv('old_name.txt','new_name.txt')  # 0 - renames file old_name.txt to new_name.txt

FileUtils.chmod("u+x", "my_file.exe")                     # ["my_file.exe"] - adds execute access for user

FileUtils.chown("new_user", "new_group", "my_file.txt")   # updates the user and group owners of my_file.txt
FileUtils.chown("new_user", nil, "my_file.txt")           # updates only the user owner of my_file.txt
FileUtils.chown(nil, "new_group", "my_file.txt")          # updates only the group owner of my_file.txt
```

See also [[File IO]]

### Delete

```
File.delete('file_to_delete.txt')
FileUtils.rm('file_to_delete.txt')
```

