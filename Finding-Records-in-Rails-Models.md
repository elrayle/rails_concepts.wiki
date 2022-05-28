```
Role.find(1)                  # find Role with column=id and value=1
Role.find_by_id(1)            # SAME find Role with column=id and value=1
Role.find_by_name('admin')    # find Role with column=name and value=admin

Role.all                      # lists all rows with all column values in the Role table as an array

Role.first                    # return all column values for first record in table Role
Role.last                     # return all column values for last record in table Role

Role.where("name='admin'")                    # find all Role records where column=name and value=admin
Role.where("name='admin' AND id=1")           # find all Role records where name=admin AND id=1
Role.where(:name => 'admin')                  # find all Role records where column=name and value=admin
Role.where({name: 'admin, id: 1})             # find all Role records where name=admin AND id=1

Role.all.order("name ASC")                    # sort all records ascending on column name
Role.order("name DESC")                       # sort all records descending on column name
Role.where(:name => 'admin').order("id ASC")  # sort selected records ascending on column id
Role.where(:name => 'admin').order("id DESC") # sort selected records descending on column id

Role.limit(20)                                # return first 20 records
Role.order("name ASC").limit(20)              # return first 20 records after sorting on column name
Role.order("name ASC").limit(20).offset(40)   # return 20 records starting at record 40 after sorting


Role.all.map { |r| r.name }                   # limit result values to just the name column
Role.all.map { |r| [r.name,r.id] }            # limit result values to name and id columns (values only)
Role.all.map { |r| {id: r.id, name: r.name} } # limit result values to name and id columns using hash labels to identify columns 
```