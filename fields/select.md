# Select

```json
{
  "id": "select",
  "type": "select",
  "size": "half",
  "label": "label",
  "description": "description",
  "required": true,
  "multiple": true,
  "options": [
    {
      "label": "label1",
      "value": "value1"
    },
    {
      "label": "label2",
      "value": "value2"
    }
  ],
}
```

The **select** field makes the user choose between its options.

## Options

For the general settings fields, check the [getting started page](../fields/getting-started).

### Custom options

The select field has several additional settings:

- `"multiple"` defines whether the user can select just one or multiple options.
- `"options"` contains the options from which the user is able to choose. Each option has two fields:
  - `"label"` contains the text displayed in the UI.
  - `"value"` contains the value that gets saved to the database.
- `"async"` defines the select like an async select and define the options to the ajax call and accepts:
 - `"endpoint"` define the url to call and the default value is `"/wp-json/aeria/search"`
 - any other key/value that you want to pass to the endpoint (es. "post_type": "book" to get only the book's posts)
- `"dependsOn"` (only for ajax field) define a related field that you want to use to get a parameter for the ajax call and accepts:
 - `"id"` is the field id
 - `"key"` is the key to use in the ajax call

## Filters

You can filter the field's fetched value by calling WordPress' add_filter with the tag `"aeria_get_select"`. 