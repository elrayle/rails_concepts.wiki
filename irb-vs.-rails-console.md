### Starting up an interactive test environment

irb and rails console are both used as an interactive test environment.

To test ruby basics:
```
irb
```

To execute with app's load path:
```
bundle exec irb
```

To test in full app context:
```
bundle exec rails c
```

### loading files

Within irb or rails console:
```
load ruby_file.rb
```

Some gems may need a require statement to work:
```
require 'json'
json_hash = JSON.parse(json_str)
```

