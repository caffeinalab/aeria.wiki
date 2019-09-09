> ⚠️ **Warning**: This page refers to Aeria v1, therefore the informations in it are deprecated and will not work on Aeria v3.

Con AeriaPost è possibile ottenere lo schema completo di un ```post```

## Esempio di utilizzo

```php
$aeria_post = new AeriaPost($post_id);  // post_id | post
```

## Return Values

* `id` ID del post
* `title` Titolo del post
* `content` Content del post
* `excerpt` Excerpt del post
* `date` Data di creazione del post
* `slug` Slug del post
* `order` Menu order del post
* `permalink` Permalink del post
* `type` Post Type
* `parent` ID del post genitore
* `fields` Oggetto contenente tutti i metabox del post (vedi AeriaMetabox)
* `thumbs` Oggetto contenente la featured image del post (`thumbs->big`, `thumbs->small`, `thumbs->medium`)
* `tags` Oggetto contenente i tags del post
* `categories` Oggetto contenente le categorie del post

---

[Go To Codex](http://codex.wordpress.org/it:Riferimento_classi/WP_Post)