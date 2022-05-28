```
Role.find(1)                  # find Role with column=id and value=1
Role.find_by_id(1)            # SAME find Role with column=id and value=1
Role.find_by_name('admin')    # find Role with column=name and value=admin

Role.all                      # get all rows with all column values in the Role table as an array
Role.all.map { |r| r.name }                   # limit result values to just the name column
Role.all.map { |r| [r.name,r.id] }            # limit result values to name and id columns (values only)
Role.all.map { |r| {id: r.id, name: r.name} } # limit result values to name and id columns using hash labels to identify columns 
Role.each { |r| puts "id=#{r.id}  name=#{r.name}" }  # take an action using each result record

Role.limit(20)                                # return first 20 records
Role.order("name ASC").limit(20)              # return first 20 records after sorting on column name
Role.order("name ASC").limit(20).offset(40)   # return 20 records starting at record 40 after sorting
Role.all.order("name ASC")                    # sort all records ascending on column name
Role.order("name DESC")                       # sort all records descending on column name

Role.first                                    # return all column values for first record in table Role
Role.last                                     # return all column values for last record in table Role

Role.where("name='admin'")                    # find all Role records where column=name and value=admin
Role.where("name='admin' AND id=1")           # find all Role records where name=admin AND id=1
Role.where(name: 'admin')                     # find all Role records where column=name and value=admin
Role.where({name: 'admin, id: 1})             # find all Role records where name=admin AND id=1

Role.where(name: 'admin').order("id ASC")     # sort selected records ascending on column id
Role.where(name: 'admin').order("id DESC")    # sort selected records descending on column id

Role.pluck(:name)                             # get all values for column=name
Role.distinct.pluck(:name)                    # get all distinct values for column=name
Role.where(name: 'admin').pluck(:id)          # get values for column=id where name='admin'
Role.where(name: 'admin').limit(5).pluck(:id) # get values for column=id for the first 5 records where name='admin'
```

### Common Calculations
Resource: [Module: ActiveRecord::Calculations](https://www.rubydoc.info/docs/rails/ActiveRecord/Calculations)
```
#average(column_name)                         # calculate the average of values in the specified column
#maximum(column_name)                         # calculate the maximum of values in the specified column
#minimum(column_name)                         # calculate the minimum of values in the specified column
#sum(column_name)                             # calculate the sum of values in the specified column
#count(column_name = nil)                     # count all records if nil; otherwise, count all records with a value for column_name
                                              # if appended after a method that limits results, it will count the number of results
#calculate(operation, column_name)            # operation = the name of one of the calculation methods (:average, :sum, :count, etc.)

#ids                                          # same as .pluck(:id) or the table's primary key which is usually the :id column
#pluck(*column_name)                          # get the values of one or more columns without loading the entire record for each
#pick(*column_name)                           # shortcut for pluck except it will only return the first value
   Role.where(id: 1).pick(:name)              # typically used when the result is already limited to one record
```

