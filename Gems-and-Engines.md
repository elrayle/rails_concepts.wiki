_NOTE: For this document, gems and engines are referred to using the generic term `gem` to simplify the documentation and make it easier to read.  You can assume that the comments apply to both unless there is a note specifically saying it applies to one or the other._

## Common to both gems and engines

### including gems through _GEM_NAME_.gemspec

The `*.gemspec` file is used by gems to include dependencies in the built and released gem.

```
# use latest released version
spec.add_dependency 'valkyrie'

# restrict which released version to use (See Versioning Restrictions notes below for more info on version restrictions.)
spec.add_dependency 'valkyrie', '~> 2', '>= 2.1.1'
```

_NOTE: If dependency is used for development or testing only, include it using the following syntax.

```
# will not be included when building the gem file
spec.add_development_dependency "capybara", '~> 3.29'
```

### including gems through Gemfile

The `Gemfile` is used primarily by applications to include dependencies.  One will exist for gems, but the contents will not be included in the built gem.

_NOTE: For testing gems locally, you can comment out the dependency definition in the `*.gemspec` file and use one of the following in the gem's `Gemfile`._

```
# use latest released version
gem "hyrax"

# restrict which released version to use (See Versioning Restrictions notes below for more info on version restrictions.)
gem "hyrax", "~> 3.1"

# use code from local instance of repo
gem "hyrax", :path => "/full/local/path/to/hyrax"

# get main branch from a git repository
gem "hyrax", :git => 'git@github.com:samvera/hyrax.git'
 
# github syntax to get main branch of the same repository
gem "hyrax", :github => 'samvera/hyrax'
 
# github syntax to get a specific branch of the repository
gem "hyrax", :github => 'samvera/hyrax', :branch => 'patch-1'
 
# github syntax to get a specific commit of the repository
gem "hyrax", :github => 'samvera/hyrax', :tag => '4e9fbd3bade894d20ebf67170033128f31c54208'
```

### Versioning Restrictions for including a released gem

```
'= 2.2.1'            # pin to an exact version
'>= 2.2.0'           # all versions from 2.2.0 forward are good
'>= 2.2.0', '< 3.0'  # all versions from 2.2.0 thru 3.0 (not inclusive)
'~> 2.2.0'           # all versions from 2.2.0 thru 2.3.0 (not inclusive)
'~> 2.2'             # all versions from 2.2 thru 3.0 (not inclusive)
'~> 2.2', '>= 2.2.1' # all versions from 2.2.1 thru 3.0 (not inclusive)
```

## Creating a gem/engine

### Creating a gem

_NOTE: This is specific to creating a gem._

```
bundle gem _MY_GEM_
```

### Creating an engine

_NOTE: This is specific to creating an engine._

**Reference:**
* [Getting Started with Engines](http://guides.rubyonrails.org/engines.html) (guides doc)
* [Build your own commerce Engine](https://www.youtube.com/watch?v=QJ8IRlRcFhI) (youtube)

```
rails plugin new _MY_ENGINE_ --full --mountable
```


## Releasing an engine/gem

Execute the following in the terminal command line at the root of the engine/gem repo.

```
gem build hyrax.gemspec    # generates file hyrax-2.2.1.gem
gem push hyrax-2.2.1.gem   # pushes the gem to rubygems.org
```

_NOTE: The version for the gem/engine is identified by `spec.version` in `*.gemspec` file._


## Using an engine

If the engine has UI components, which they typically do, you will need to mount the engine to have access to its routes.

Edit `config/routes.rb` and add:
```
#  mount _ENGINE_NAME_::Engine => "/path_for_engine"
mount Qa::Engine => "/authorities"
```

