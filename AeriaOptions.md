Con AeriaOptions è possibile creare una pagina di opzioni (checkbox list) come sottovoce del menu `Settings`

---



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