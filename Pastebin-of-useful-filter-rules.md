### Linked record yes/no
```php
->callback('linked', [
    'callback' => function (SelectQuery $query, array $args, $filter) {
        $linked = (bool)$args['linked'];
        if ($linked) {
            $query->where(['Products.supplier_id IS NOT' => null]);
        } else {
            $query->where(['Products.supplier_id IS' => null]);
        }
    },
])
```
Same works for `in_stock` and `stock > 0` vs `stock <= 0` etc.


### Range filter (combination of min/max):

TBD