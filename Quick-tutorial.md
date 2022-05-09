# First steps tutorial

I assume you have installed Silly DB and "ploped" the templates (see ["installation"](https://github.com/byoso/silly_db/wiki/Installation)).

## Basic settings

Your main.py may look like this:

```python
import os

from silly_db.db import DB

# the base directory is absolutely needed, otherwise your app will work fine in development, but will crash on deployment.
BASE_DIR = os.path.abspath(os.path.dirname(__file__))

# Database initialized here
db = DB(
    base=BASE_DIR,
    file="database/my_db.sqlite3",
    migrations_dir="database/migrations")
# makes the new migrations only from the migrations_dir
db.migrate_all()
```
In your database/migrations directory, you will find 2 .sql files, that are the migrations. I wont explain SQL here of course, you will find plenty of ressources on the web.