Instead of relying on the presence of `searchConfiguration()` in the table class I think a trait that adds a `filters()` method that returns a manager instance would be better. The interface could be similar to validation:

```php
// Add filters to the "index" collection
$this->filters('index')
    ->add('field_name', 'like', $options)
    ->add('other_field', 'value', $options)

// Add filters to "otherName"
$this->filters('otherName')
    ->add('field_name', 'compare', $options);

// Returns all filters for the "index" collection
$this->filters('index')->get();

// The find call could look like this then for example
 $query = $this->Country
    ->find('search', [$this->request->query, 'index'])
    ->where(['name !=' => null])
    ->order(['Country.id' => 'asc'])
    ->contain([
        'Cities'
    ]);

// Or maybe this?
 $query = $this->Country
    ->applyFilter('index', $this->request->query)
    ->where(['name !=' => null])
    ->order(['Country.id' => 'asc'])
    ->contain([
        'Cities'
    ]);
```

