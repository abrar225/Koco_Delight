<img src=".github/project-cover.svg" width="100%" alt="Koco Delight · An artisan chocolate catalog with an admin workspace.">

[Storefront](index.html) · [Catalog logic](script.js) · [Admin](admin.html)

An artisan chocolate storefront built with HTML, CSS and JavaScript. The customer catalog and administration screens share a Firebase integration.

## Preview the storefront

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the catalog](http://127.0.0.1:8000/). Use an isolated Firebase project for any write tests. Serving the static files alone does not configure database permissions.

## Source map

| Interface | Markup | Logic |
| --- | --- | --- |
| Storefront | [index.html](index.html) | [script.js](script.js) |
| Administration | [admin.html](admin.html) | [admin.js](admin.js) |

The `*_Gemini.html` files are alternate versions. Start with the main pair above.
