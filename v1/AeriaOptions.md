> ⚠️ **Warning**: This page refers to Aeria v1, therefore the informations in it are deprecated and will not work on Aeria v3.

Con AeriaOptions è possibile creare una pagina di opzioni (checkbox list) come sottovoce del menu `Settings`

---

![AeriaOptions](https://s3-eu-west-1.amazonaws.com/aeria/aeriaoptions.png)

---

## Esempio di implementazione (Registrazione)

```php
AeriaOptions::register([
    'show-footer-menu' => 'Visualizza il menu nel footer',
    'show-flags' => 'Visualizza le bandierine lingua'
]);
```

==== Esempio di implementazione (Ottenere i valori) ====

```php
$show = AeriaOptions::get('show-footer-menu');
```