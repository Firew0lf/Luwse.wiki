Actually you can send pages created as strings, or generate them with a function. Another cool thing with route functions is you can return strings (the page), but also status codes and files.

For the status codes, it's simple:
```
addRoute("/error/[%d]+",function(header)
  local err = tonumber(header.uri:sub(-3,-1))
  if not err or (err < 100 or err > 999) then return (header.uri:sub(-3,-1).." is not a valid error.") end
  return err, "Example error"
end)
```
You just have to return the number of the status code ! Here, the function takes the number in the URI as a string, changes it to a number and checks if the number is valid before returning it. If you want to try, type "<hostname>/err/418" in your browser, and watch what it does :) .
You can also return non-standard status codes, even negatives, but they will be displayed as "Unknown". The message "Example error" can be changed to anything you want.

Now, the files. It's pretty simple too, here is an example for "/static/filename":
```
addRoute("/static/[^/]+",function(header)
  print(header.uri:sub(9,-1))
  local file = io.open("./static/"..header.uri:sub(9,-1), "rb")
  return file
end
)
```
Then, the file will be read and sent as 512 bytes chunks, and automatically closed.