### Install a specific version of Ruby
```
rvm install 1.9.3
```

### Create a gemset
```
rvm use new_gemset_name --create

rvm use ruby-2.1.2@rails4.1 --create
```


### List gemsets
```
rvm gemset list
```

### Use a gemset
```
rvm existing_gemset_name

rvm ruby-2.1.2@rails4.1
```


### Install a specific version of rails

Code below creates and uses a gemset and then installs rails into that gemset.
```
rvm use ruby-2.1.2@rails4.1 --create
gem install rails --version=4.1.0
```

Code below does the same as above but installs latest stable version of rails, which I knew at the time was rails 4.1.0.
```
rvm use ruby-2.1.2@rails4.1 --create
gem install rails
```

### Updating gems in a gemset
* gemset use - defines which gem set the commands are working with
* gem list - lists all gems installed in the current gemset (i.e., the one set using 'rvm gemset use')
* gem outdated - lists any gems in the current set that are outdated
* gem update - updates any outdated gems in the current set

```
rvm gemset use global
gem list
gem outdated
gem update
```
