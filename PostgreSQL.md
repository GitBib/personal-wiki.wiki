## duplicate key value violates unique constraint

_table:_ item

_primary key:_ id

**answer:**

`SELECT setval(pg_get_serial_sequence('item', 'id'), coalesce(max(id), 0)+1 , false) FROM item;`