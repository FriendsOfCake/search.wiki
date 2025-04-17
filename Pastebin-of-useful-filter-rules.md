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

Here we need to make one of the two a dummy one just so the value is parsed into the "args".
The other rule then does the actual filtering.

```php
->callback('price_max', [
    'callback' => function (SelectQuery $query, array $args, $filter) {
        return false;
    },
])
->callback('price_min', [
    'callback' => function (SelectQuery $query, array $args, $filter) {
        $min = (int)$args['price_min'];
        $max = (int)($args['price_max'] ?? null);
        if (!$min && !$max || $max < $min) {
            return false;
        }

        $query->where(['price >=' => $min, 'price <=' => $max]);

        return true;
    },
]);
```