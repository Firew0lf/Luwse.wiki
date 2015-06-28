Cookies are pretty cool: they can store data in the client's browser, they can be used for everything ... And Luwse supports them !

To create a cookie, you first need to know what is the format of a cookie, it's very simple, you just need a name and a value, for example: "username" is equal to "Toto" is "cookiefied" as `username=Toto`.

Now, if you want to send to cookie to the client, you just need to add the cookie in the cookies table, like this:

```
addRoute("/setcookie/",
function(header)
  local stuff = {} --this table stores parameters for the response header
  stuff.cookies = {} --we create the cookies table
  stuff.cookies[1] = "username=Toto"
  return "Cookie created !", stuff
end)
```

Now, you can connect to your server on the page "/setcookie/" and see the cookie in the page's infos.

Actually you can set the cookie, but get it is as simple:
```
addRoute("/getcookie/",
function(header)
  local cookie = header.cookies[1]
  return cookie
end)
```
This will send the content of the cookie to your browser as a page.