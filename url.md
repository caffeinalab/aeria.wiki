# Url

```json
{
  "type": "url",
  "id": "input-url",
  "value": "value",
  "label": "input-url",
  "description": "description",
  "size": "half",
  "step": 2,
  "placeholder": "placeholder",
  "required": true
}
```

The **email** field can input/output a single email.

## Options

For the general settings fields, check the [getting started page](../fields/getting-started).

### Custom options

The text field has two additional options:

- `"placeholder"` stores a placeholder for the field, which is displayed in editing mode.
- `"defaultValue"` contains the default value for the text field.

## Filters

You can filter the field's fetched value by calling WordPress' add_filter with the tag `"aeria_get_base"`. 