`addRoute()` can also take a function as argument 2, which will generate the code dynamically. This function must take the request header as first argument.
Here is a basic example:
```
addRoute("/random/", function(header)
  local length = math.random(1, 20)
  local text = ""
  for i=1, length do
    text = (text..string.char(math.random(32, 128)))
  end
  return text
end)
```

This will display a random string at /random/