Con AeriaSES è possibile utilizzare il servizio Amazon SES sfruttando ```wp_mail```

## Esempio di implementazione

```php
AeriaSES::init(SES_KEY, SES_SECRET, SES_REGION);
AeriaSES::enable(); // override wp_mail
```