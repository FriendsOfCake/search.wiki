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

For this to work, we also need to define emptiness across two fields and pass that to the `SearchComponent`:
```php
// In your controller
$checkEmpty = function ($value, array $params) use (Price $minPrice, Price $maxPrice): bool {
    $minValue = (int)$minPrice->price;
    $maxValue = (int)ceil((float)$maxPrice->price);

    if (empty($params['price_min']) || empty($params['price_max'])) {
        return true;
    }

    if ((string)$minValue === $params['price_min'] && (string)$maxValue === $params['price_max']) {
        return true;
    }

    return false;
};
$this->Search->setConfig('emptyValues', [
    'price_min' => $checkEmpty,
    'price_max' => $checkEmpty,
]);
```