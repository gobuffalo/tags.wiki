The `form.FormFor` type can be used to generate HTML forms for a specified model.

So given this `Talk` model:

```go
type Talk struct {
	ID            int          `json:"id" db:"id"`
	CreatedAt     time.Time    `json:"created_at" db:"created_at"`
	UpdatedAt     time.Time    `json:"updated_at" db:"updated_at"`
	UserID        int          `json:"user_id" db:"user_id"`
	Title         string       `json:"title" db:"title"`
	Description   nulls.String `json:"description" db:"description"`
	Notes         nulls.String `json:"notes" db:"notes"`
	ParentID      nulls.Int    `json:"parent_id" db:"parent_id"`
	Abstract      string       `json:"abstract" db:"abstract"`
	AudienceLevel string       `json:"audience_level" db:"audience_level"`
	IsPublic      nulls.Bool   `json:"is_public" db:"is_public"`
	TalkFormatID  int          `json:"talk_format_id" db:"talk_format_id"`
}
```

and this template:

```erb
<%= form_for( talk, {action:"/talks", method: "PUT"}) { %>

<div class="row">
  <div class="col-md-12">
    <%= f.InputTag("Title") %>
  </div>
  <div class="col-md-6">
    <%= f.TextArea("Abstract", {hide_label: true}) %>
  </div>


  <div class="col-md-6">
    <%= f.SelectTag("TalkFormatID", {options: talk_formats}) %>
    <%= f.SelectTag("AudienceLevel", , {options: audience_levels}) %>
  </div>

  <div class="col-md-12">
    <%= f.TextArea("Description", {rows: 10}) %>
  </div>

  <div class="col-md-12">
    <%= f.TextArea("Notes", {rows: 10}) %>
  </div>
</div>
<% } %>
```

you will get output similar to this:

```html
<form action="/talks" id="talk-form" method="POST">
  <input name="authenticity_token" type="hidden" value="cd998be98a99b452481c43fd3e4715e4e85333a45b982ac999">
  <input name="_method" type="hidden" value="PUT">
  <div class="row">
    <div class="col-md-12">
      <div class="form-group">
        <label>Title</label>
        <input class="form-control" id="talk-Title" name="Title" type="text" value="My Title">
      </div>
    </div>
    <div class="col-md-6">
      <div class="form-group">
        <textarea class="form-control" id="talk-Abstract" name="Abstract">some data here</textarea>
      </div>
    </div>

    <div class="col-md-6">
      <div class="form-group">
      <label>TalkFormatID</label>
        <select class="form-control" id="talk-TalkFormatID" name="TalkFormatID">
          <option value="0" selected>Talk</option>
          <option value="1">Lightning Talk</option>
          <option value="2">Workshop</option>
          <option value="3">Other</option>
        </select>
      </div>
      <div class="form-group">
        <label>AudienceLevel</label>
        <select class=" form-control" id="talk-AudienceLevel" name="AudienceLevel">
          <option value="All" selected>All</option>
          <option value="Beginner">Beginner</option>
          <option value="Intermediate">Intermediate</option>
          <option value="Advanced">Advanced</option>
        </select>
      </div>
    </div>

    <div class="col-md-12">
      <div class="form-group">
        <label>Description</label>
        <textarea class=" form-control" id="talk-Description" name="Description" rows="10">some data here</textarea>
      </div>
    </div>

    <div class="col-md-12">
      <div class="form-group">
        <label>Notes</label>
        <textarea class=" form-control" id="talk-Notes" name="Notes" rows="10">some data here</textarea>
      </div>
    </div>
  </div>
</form>
```

### FormFor vs Form

It is different than `form.Form` in the sense that FormFor is made to build forms when you have a model for it, causing the signature of their methods is different, p.e:

(FormFor) f.InputTag:

```erb
<%= form_for( talk, {action:"/talks", method: "PUT"}) { %>
...
<%= f.InputTag("Title") %>
```

(Form) f.InputTag
```erb
<%= form({action:"/talks/"+talk.ID, method: "PUT"}) { %>
...
<%= f.InputTag({name:"Title", value: talk.Title }) %>
```