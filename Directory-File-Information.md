**References:**
* [File](https://ruby-doc.org/core-3.0.0/File.html)

## Directory info

```
File.exist?('good_dir')            # true  - good_dir exists
File.exist?('BOGUS_dir')           # false - BOGUS_dir does not exist
File.file?('subdir')               # false - always false for directories
File.directory?('subdir')          # true  - always true for directories
File.readable?('subdir')           # true if subdir is readable by current user; otherwise, false
File.writable?('subdir')           # true if subdir is writable by current user; otherwise, false
File.executable?('subdir')         # true if subdir is executable by current user; otherwise, false

File.size('empty_dir')             # 64 - not sure why an empty dir reports 64 bytes; clearly, it is not the number of files and subdirs

File.dirname('subdir')             # "."
File.dirname('/Users/Joe/subdir')  # "/Users/Joe"
File.expand_path('subdir')         # "/Users/Joe/subdir"
File.basename('Users/Joe/subdir')  # "subdir"

File.mtime(".")                    # 2022-03-25 12:44:40.183479177 -0400 - last time modified
File.atime(".")                    # 2022-03-25 12:44:40.183479177 -0400 - last time accessed
```

## File info

```
File.exist?('good.txt')              # true  - good.txt exists
File.exist?('BOGUS.txt')             # false - BOGUS.txt does not exist
File.file?('good.txt')               # true  - always true for files
File.directory?('good.txt')          # false - always false for files
File.readable?('read_only.txt')      # true  - read_only.txt is a readable file
File.writable?('read_only.txt')      # false - read_only.txt is not a writable file
File.writable?('test.txt')           # true  - test.txt is a writable file
File.executable?('read_only.txt')    # false - read_only.txt is not an executable file
File.executable?('test.sh')          # true  - test.sh is an executable file

File.size('good.txt')                # 41 - number of bytes in the file

File.dirname('good.txt')             # "."
File.dirname('/Users/Joe/good.txt')  # "/Users/Joe"
File.expand_path('good.txt')         # "/Users/Joe/good.txt"
File.basename('Users/Joe/good.txt')  # "good.txt"
File.extname('good.txt')             # ".txt"
File.extname('Gemfile')              # ""

File.mtime(Gemfile)                  # 2022-03-18 08:02:10.845532009 -0400 - last time modified
File.atime(Gemfile)                  # 2022-03-25 12:44:40.183479177 -0400 - last time accessed
```

Same methods also available on an instance of File...

```
fil = File.open("test.txt", "w")

fil.stat.file?                       # true  - always true for a file
fil.stat.directory?                  # false - always false for a file
fil.stat.readable?                   # true if fil is readable by current user in the OS; otherwise, false
fil.stat.writable?                   # true if fil is writable by current user in the OS; otherwise, false
fil.stat.executable?                 # true if fil is executable by current user in the OS; otherwise, false

fil.mtime                            # 2022-03-18 08:02:10.845532009 -0400 - last time modified
fil.atime                            # 2022-03-25 12:44:40.183479177 -0400 - last time accessed
```

## Paths

```
>> File.expand_path(".")
=> "/Users/Joe"                      # full path of current directory

>> File.dirname(__FILE__)
=> "."                               # current directory

>> File.join('each','directory','on','the','path')
=> "each/directory/on/the/path"      # relative
 
>> File.join(' ','each','directory','on','the','path')
=> "/each/directory/on/the/path"     # absolute starts with ' '
 
>> File.join(File.dirname(__FILE__), '..', "Exercise\ Files")
=> "./../Exercise Files"     # GOOD ESCAPE -- get space in file name by escaping a space with \
 
>> File.join(File.dirname(__FILE__), '..', 'Exercise\ Files')
=> "./../Exercise\\ Files"   # BAD ESCAPE -- escaping requires double quotes
```