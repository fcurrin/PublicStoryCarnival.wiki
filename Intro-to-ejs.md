## EJS
ejs is a templating language that gives you the ability to render html files dynamically.

In app.js, when we make a call like `res.render("file.html", {key1:"value1", key2:"value2"})`, we can then access those data values in file.html.

To do this, we use special tags in the html file around the passed data we want to access. For example: `<h1><%= key1 %></h1>`.

We can also use logic to dynamically display content. For example:

```
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```

This will display a dynamic value `user.name` only if `user` is defined.

For more details and examples, check out the [ejs docs](https://ejs.co/).