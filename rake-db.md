[Rails Guide for migrations](http://guides.rubyonrails.org/migrations.html)

```
rake db:create               # creates the database for the current env
rake db:create:all           # creates the databases for all envs
rake db:drop                 # drops the database for the current env
rake db:drop:all             # drops the databases for all envs
rake db:reset                # runs db:drop db:setup

rake db:migrate              # runs migrations for the current env that have not run yet
rake db:migrate:up VERSION=20140717120000       # runs one specific migration
rake db:migrate:down VERSION=20140717120000     # rolls back one specific migration
rake db:migrate:status       # shows current migration status
rake db:migrate:redo         # runs (db:migrate:down db:migrate:up) or (db:rollback db:migrate:migrate) depending on the specified migration
rake db:migrate RAILS_ENV=test
bin/rails db:migrate RAILS_ENV=test

rake db:drop db:create db:migrate
rake db:drop db:create db:migrate RAILS_ENV=test

rake db:rollback             # rolls back the last migration
rake db:rollback STEP=3      # rolls back the last 3 migrations
rake db:forward              # advances the current schema version to the next one

rake db:seed                 # (only) runs the db/seed.rb file
rake db:schema:load          # loads the schema into the current env's database
rake db:schema:dump          # dumps the current env's schema (and seems to create the db as well)
rake db:setup                # runs db:schema:load, db:seed
```