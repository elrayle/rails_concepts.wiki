## Usage
### Creating a logger

Edit `/config/environments/development.rb`
```
config.debug_logger = Logger.new('log/debug_error.log')
```

_NOTE: You may need to create the file before trying to use it._

### Writing to the log
```
Rails.configuration.debug_logger.warn 'The message to log...'
```
