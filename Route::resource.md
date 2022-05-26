 
```
Route::resource('users', 'UsersController');
```
 

 

| CRUD | Helper | Verb | Path | Action | Controller/Action | Purpose
| --- | --- | --- | --- | --- | --- | ---
| create | new_user_path | GET | /users/new | new | users#new | display new record form
| create | users_path | POST | /users | create | users#create | process new record form
| read | users_path | GET | /users | index | users#index | list records
| read | user_path | GET | /users/{id} | show | users#show | display a single record
| update | edit_user_path | GET | /users/{id}/edit | edit	| users#edit | display edit record form
| update | user_path | PUT\|PATCH | /users/{id} | update | users#update | process edit record form
| delete | ? | ? | ? | delete | users#delete | display delete record form
| delete | user_path | DELETE | /users/{id} | destroy | users#destroy | process delete record form

 

You can exclude any of these routes using the following syntax...
```
Route::resource('users', 'UsersController', [
  'except' => ['edit','create']
]);
```
 

You can select a subset of routes to create using the following syntax...
```
Route::resource('users', 'UsersController', [
  'only' => ['index','show']
]);
```
 

#### Accessing _path helper from code...

via app
```
# helper_path 
new_curation_concerns_title_work_path

# main_app.helper_path
main_app.new_collection_path
```

via Rails Engine
```
# EngineName.helper_path 
Sufia.dashboard_index_path
```