Tags provides a convenient way to build an HTML <input> element with `type="radio"`:

```erb
<%= f.RadioButtonTag({name: "MyDrink"}) %>
```

That produces:

```html
<label>
  <input class=" form-control" name="MyDrink" type="radio" checked />
</label>
```

You can easily change the label content with

```erb
<%= f.RadioButtonTag({name: "MyDrink", label: " Water"}) %>
```

That produces:

```html
<label>
  <input class=" form-control" name="MyDrink" type="radio" checked /> Water
</label>
```