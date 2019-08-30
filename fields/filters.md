# Filters

Want to manipulate fields while you're saving or fetching them? Aeria keeps you covered. You can filter fields while saving them, or getting them.

## Editing the fetched field by type

Want to filter a specific field type? Just use `aeria_get_` followed by the field type. Right now, these filters are available:

* `aeria_get_base` for base fields. Please note that every field is affected by this one.
* `aeria_get_gallery` for galleries.
* `aeria_get_picture` for pictures.
* `aeria_get_relation` for relationship fields.
* `aeria_get_repeater` for repeater fields.
* `aeria_get_sections` for sections.
* `aeria_get_select` for select fields. 
* `aeria_get_switch` for switches.

## Editing the fetched field by ID

Want to filter a specific field? Just use `aeria_get_` followed by the field's key. For example, if we wanted to edit the `input-textarea` field in the `metaexample` metabox,

```php
add_filter("aeria_get_metaexample-input-textarea", function ($value, $config){
  return $value."edited";
}, 10, 2);
```

## Editing the setted field by ID

Want to filter a specific field while it is being saved? You can use `aeria_set_` followed by the field's key. For example, if we wanted to edit the `input-textarea` field in the `metaexample` metabox,

```php
add_filter("aeria_set_metaexample-input-textarea", function ($value, $config){
  return "I have hijacked this field's value!";
}, 10, 2);
```

