### Controllers

C - create
```
#new                  # creates a new instance for `new` view to use
#create               # processes the instance filled by the `new` view's form and saves it (typically redirects to `show` view)
```

R - read
```
#index                # get all records from the model for display in the `index` view
#show                 # get a single record from the model for display in the `show` view
```

U - update
```
#edit                 # populates an instance with the current values for `edit` view to use
#update               # processes the instance modified by the `edit` view's form and saves the changes (typically redirects to `show` view)
```

D - delete
```
#delete               # populates an instance with the current values for `delete` view to use
#destroy              # processes the delete request from the `delete` view's form (typically redirects to `index` view)
```
