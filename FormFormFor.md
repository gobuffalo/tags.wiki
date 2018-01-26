## FormFor vs Form

A common question and point of confusion is the difference between `Form` and `FormFor`.

`form.FormFor` is different than `form.Form` in the sense that `form.FormFor` is made to build forms when you have a model for it, you can think in it as an extension of `form.Form`, causing the signature of tags inside `FormFor` is different than `Form`, p.e:

Using FormFor in this case:

```erb
<%= form_for( talk, {action:"/talks"}) { %>
...
<%= f.InputTag("Title") %>
```

Would be the equivalend of using Form in the following way:

```erb
<%= form({action:"/talks/"+talk.ID, method: "PUT"}) { %>
...
<%= f.InputTag({name:"Title", value: talk.Title }) %>
```

Something that might not be evident is that in the example form_for sets the method to be PUT if talk.ID is not nil, identifying it has to call for an update instead of a creation.