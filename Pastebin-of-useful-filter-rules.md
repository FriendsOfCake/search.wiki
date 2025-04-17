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
		$min = isset($args['price_min']) ? (int)$args['price_min'] : 0;
		$max = isset($args['price_max']) ? (int)ceil((float)$args['price_max']) : 0;

		if (!$min && !$max || $max < $min) {
			return false;
		}

		return true;
	},
])
->callback('price_min', [
	'callback' => function (SelectQuery $query, array $args, $filter) {
		$min = isset($args['price_min']) ? (int)$args['price_min'] : 0;
		$max = isset($args['price_max']) ? (int)ceil((float)$args['price_max']) : 0;
		if (!$min && !$max || $max < $min) {
			return false;
		}

		$query->where(['price >=' => $min, 'price <=' => $max]);

		return true;
	},
]);
```

For this to work, we also need to remove those from the query if there is no actual "search" (default values):
```php
// Trick to avoid it being counted as isSearch for default range
$queryParams = $this->request->getQuery();
if ($min && (int)$this->request->getQuery('price_min') === (int)$min->price && $max && (int)$this->request->getQuery('price_max') === (int)ceil((float)$max->price)) {
	unset($queryParams['price_min']);
	unset($queryParams['price_max']);
}

$query = $productsTable->find('search', search: $queryParams);
```