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

### Default Filter Value (without triggering isSearch)

Sometimes you want a filter to apply a non-empty default condition.
For example, showing only "enabled" records by default, with options to show "disabled" or "all".
Using default config would show reset button even in default case.

The key is using `alwaysRun: true` with `filterEmpty: false`, and returning `false` from your callback for the default state.

```php
// In your FilterCollection
$this->callback('status', [
    'callback' => function (SelectQuery $query, array $args, $filter): bool {
        $value = $args['status'] ?? null;

        if ($value === '-1') {
            // "All" - user explicitly chose no filter
            return true; // Counts as active search
        }
        if ($value === '0') {
            // "Inactive" - user explicitly chose this
            $query->where(['Records.active' => false]);
            return true; // Counts as active search
        }

        // Default (empty or null) = active records only
        $query->where(['Records.active' => true]);
        return false; // Default state, doesn't count as active search
    },
    'alwaysRun' => true,
    'filterEmpty' => false,
]);
```

In your template, use empty string for the default option:

```php
<?= $this->Form->control('status', [
    'type' => 'select',
    'options' => [
        '' => __('Active'),      // Default - empty string
        '0' => __('Inactive'),
        '-1' => __('All'),
    ],
]) ?>

<?php if ($this->Search->isSearch()) { ?>
    <?= $this->Search->resetLink(__('Reset')) ?>
<?php } ?>
```

**How it works:**

- `alwaysRun: true` ensures the callback executes even when the field is not in the request
- `filterEmpty: false` prevents skipping when the value is empty
- Returning `false` from the callback tells the Search plugin this filter didn't "actively" modify the query (even though it did add a where clause)
- Returning `true` signals an active search, which makes `isSearch()` return true and shows the Reset button