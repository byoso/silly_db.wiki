

I assume that you have installed Silly DB and "ploped" the templates (see ["installation"](https://github.com/byoso/silly_db/wiki/Installation)).

## Basic settings

Your main.py may look like this:

```python
import os

from silly_db.db import DB

# the base directory is absolutely needed, otherwise your app will work fine in development, but will crash on deployment.
# the 'file' and 'migrations_dir' are relative to this base directory.
BASE_DIR = os.path.abspath(os.path.dirname(__file__))

# Database initialized here
db = DB(
    base=BASE_DIR,
    file="database/my_db.sqlite3",
    migrations_dir="database/migrations")
# makes the new migrations only, from the migrations_dir
db.migrate_all()
```
In your database/migrations directory, you will find 2 .sql files, that are the migrations. I wont explain SQL here of course, you will find plenty of ressources on the web.

## Creating the models
The string in argument passed to db.model() refers simply to the name of the sql table created within the migration files.

```python
Cat = db.model("cat")
Person = db.model("person")
```
## Queries
Try this in your main.py, and print the result.

### Some simpliest queries
```python
### try to print this, it will give you 'Selection' objects
all_cats = Cat.sil.all()
```
***Note that every method of a models begins with '.sil' (for SillyModel Instructions Level), and then the actual method. This affects only the Models, not the other objects.***

### filtering the DB.model returns a Selection object
in model.filter the condition is exactly what a sql "WHERE <condition>" is.
```python
oldest_persons = Person.sil.filter("age>40") 
```
### filtering a Selection object needs a lambda function, and returns another Selection object
this is similar with the built in 'filter' function, where the iterable is implicitly Selection.items:
```python
filtered_oldest_persons = oldest_persons.filter(lambda x: x.age > 78)
```

### Get a SelectionItem object from a model:
```python
a_cat = Cat.sil.get_id(2)
```
A Selection is an iterable collection of SelectionItem

### A powerful query with db.select()
db.select() allows you to perform a SELECT SQL query, it also returns a Selection filled with SelectionItem objects:
```python
selection = db.select("cat.id as cat_id, cat.name as pet, person.name as owner FROM cat JOIN person ON cat.owner_id=person.id")
```
### Selections can be ordered: Selection.order_by(key, reverse=False, case=False)
By default, the order is not reversed, and not case sensitive.
```
ordered_cats = all_cats.order_by('name')
```

## Displaying datas from Selection and SelectionItem, attributes or JSON
The attributes of a SelectionItem are the columns from the database:
```python
print(a_cat.name)
>>> 'Toto'
print(a_cat.id)
>>> 2
```
But Selection and SelectionItem objects can also provide a json render:
```python
a_cat_dictionary = a_cat.jsonify()
all_cats_list_of_dictionaries = all_cats.jsonify()

combination_can_be_jsonified_to = cat_owner.jsonify()

```
## Create, Update, Delete items in the database

### Create
```python
Person.sil.insert(name="Vanina", age=12) # doesn't need the 'id' as we defined it as NOT NULL AUTOINCREMENT PRIMARY KEY in the migration files.
```
The key word arguments are defining the columns and the values.

### Update
```python
Person.sil.update("age<18", name="anonymous") # Every person aged less than 18 will be renamed 'anonymous'
Person.sil.update("id=2", name='Mike', age=24) # only one person is affected, selected here with it's id.
```
### Delete
```python
Person.sil.delete("id=2") # Mike just been deleted
Person.sil.delete("age<18") # Every minor persons have been deleted

# remember that behind Silly DB, it is SQL at work, so be careful of what you do:
Person.sil.delete("1") # every one is deleted
```

## That's all folks !
This little tutorial took you far enough for most of the applications one may want to develop. Explore the code on github if you want to understand more about Silly DB.
