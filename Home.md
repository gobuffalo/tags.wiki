Welcome to the Tags wiki, on this page you will find all the information you need to use tags.

### What is Tags ?

Tags is a library build to easily build HTML tags in Go, This package is especially useful when using [http://gobuffalo.io](http://gobuffalo.io).

### How do i get Tags ?

In order to get tags you just `go get` it:

```
go get -u -v github.com/gobuffalo/tags/...
```

### Available Tags

Tags provides a set of available tag functions, some of them nested the rest can be used separately.

* [Form](/gobuffalo/tags/wiki/Form)
  * [CheckboxTag](/gobuffalo/tags/wiki/Checkbox-Tag)
  * [Label](/gobuffalo/tags/wiki/Label)
  * [InputTag](/gobuffalo/tags/wiki/InputTag)
  * [FileTag](/gobuffalo/tags/wiki/FileTag)
  * [HiddenTag](/gobuffalo/tags/wiki/HiddenTag)
  * [DateTimeTag](/gobuffalo/tags/wiki/DateTimeTag)
  * [RadioButton](/gobuffalo/tags/wiki/Radio-Button)
  * [SelectTag](/gobuffalo/tags/wiki/Select-Tag)
  * [TextArea](/gobuffalo/tags/wiki/TextArea)
  * [SubmitTag](/gobuffalo/tags/wiki/SubmitTag)
* [FormFor](/gobuffalo/tags/wiki/FormFor)
* [Pagination](/gobuffalo/tags/wiki/Pagination)
* [StylesheetTag](/gobuffalo/tags/wiki/Misc)
* [JavascriptTag](/gobuffalo/tags/wiki/Misc)


### Buffalo Available Helpers

[Buffalo](gobuffalo/buffalo) ships with 3 helpers:

* [form](/gobuffalo/tags/wiki/Form)
* [form_for](/gobuffalo/tags/wiki/FormFor)
* [pagination](/gobuffalo/tags/wiki/Pagination)

One common question is the difference between `Form` and `FormFor`, you can find details [in here](/gobuffalo/tags/wiki/FormFormFor)

### Bootstrap

In case you use Bootstrap, tags has you covered, form tags generation is covered by the bootstrap package here, you can use the bootstrap version of Form and FormFor and you're all-set.

You can read more details [in here](/gobuffalo/tags/wiki/Bootstrap-version)
