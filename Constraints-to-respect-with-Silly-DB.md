## Constraints with SQL

- Silly DB works only with sqlite3

### When creating your database, respect this 2 rules:

- Every table in the database must have a primary key called "id"
- The tables of your database must NOT use one of this reserved words as an attribute:

```python
reserved = [
    __init__,
    __str__,
    __repr__,
    __len__,
    __getitem__,
    __iter__,
    __add__,
    _copy,
    jsonify,
    exists,
    order_by,
    fusion_in,
    fusion_on,
    remove,
    all,
    filter,
    get,
    get_id,
    insert,
    delete,
    update,
]
```