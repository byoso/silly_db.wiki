## Constraints with SQL

- Silly DB works only with sqlite3

### When creating your database, respect this 2 rules:

- Every table in the database must have a primary key called "id"
- The tables of your database must NOT use this reserved words as column names:
```
sil, remove, jsonify, _copy, __add__, __iter__, __repr__, __str__
```


