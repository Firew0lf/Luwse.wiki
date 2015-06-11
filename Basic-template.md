Templates are very useful if you have many pages with many common points.
All templates are located in "./views/", and are named as "name.tpl".

A basic template (save this as views/base.tpl):
```
<!DOCTYPE html>
</html>
  <head>
    <title>{{title}}</title>
  </head>
  <body>
    {{content}}
  </body>
</html>
```

In this template, the fields `title` and `content` can be modified. For this, you will have to use the `template()` function:

```
addRoute("/template/", function(header)
  return template("base", {title="anythingYouWant", content="<h1>Big text</h1>"})
end)
```

Now, create a server with this function, and go to "localhost/template/" and watch the source code: it's the template with the fields replaced ! For more security, please don't name your fields with a regex or the `%` character.