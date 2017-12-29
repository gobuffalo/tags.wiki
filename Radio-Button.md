Tags provide a convenient way to build an HTML <input> element with `type="radio"`:

```erb
<%= f.RadioButton({name: "MyDrink"}) %>
```

That produces:

```html
<div class="form-group">
  <label>
    <input class=" form-control" name="MyDrink" type="radio" checked />
  </label>
</div>
```

You can easily change the label content with

```erb
<%= f.RadioButton({name: "MyDrink", label: " Water"}) %>
```

That produces:

```html
<div class="form-group">
  <label> Water</label>
  <label>
    <input class=" form-control" name="MyDrink" type="radio" checked /> 
  </label>
</div>
```