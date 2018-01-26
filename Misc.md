## Misc Tags

Tags provides other tags that can be useful when building html outside the form context:

### StylesheetTag

This one will generate a `<link>` useful to add your styles at the top of your page, as an example:

```go
StylesheetTag(Options{"href": "style.css"}).HTML()
```

Generates

```html
<link href="style.css" rel="stylesheet">
```

### JavascriptTag

This one generates a `script` tag, p.e:

```go
JavascriptTag(Options{"src": "base.js"}).HTML()
```

Generates

```html
<script src="base.js"></script>
```

This function also checks that you only pass one of `src` or `body`, meaning that if you pass src, the body will be cleared.
