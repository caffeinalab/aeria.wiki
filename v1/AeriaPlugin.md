Con AeriaPlugin è possibile includere ```plugins di aeria```

## Plugin Disponibili

* ```Optimize```
* ```NoComments```
* ```RewriteRulesInspector```
* ```RootRelativeURLS```
* ```UserProfilePhoto```

## Esempio di implementazione

```php
AeriaPlugin::enable([
  'Optimize',
  'RootRelativeURLS',
  'NoComments'
]);
```