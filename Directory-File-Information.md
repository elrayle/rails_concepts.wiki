## Directory info

```
File.exist?('good_dir')            # true  - good_dir exists
File.exist?('BOGUS_dir')           # false - BOGUS_dir does not exist
File.file?('subdir')               # false - subdir is not a file
File.directory?('subdir')          # true  - subdir is a directory
File.readable?('subdir')           # true if subdir is readable by current user; otherwise, false
File.writable?('subdir')           # true if subdir is writable by current user; otherwise, false
File.executable?('subdir')         # true if subdir is executable by current user; otherwise, false

File.size('empty_dir')             # 64 - not sure why an empty dir reports 64 bytes; clearly, it is not the number of files and subdirs

File.dirname('subdir')             # "."
File.dirname('/Users/Joe/subdir')  # "/Users/Joe"
File.expand_path('subdir')         # "/Users/Joe/subdir"
File.basename('Users/Joe/subdir')  # "subdir"
```

## File info

```
File.exist?('good.txt')              # true  - good.txt exists
File.exist?('BOGUS.txt')             # false - BOGUS.txt does not exist
File.file?('good.txt')               # true  - good.txt is a file
File.directory?('good.txt')          # false - good.txt is not a directory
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
```