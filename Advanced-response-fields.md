***WARNING: THIS PAGE IS OBSOLETE AND THE CODE DOESN'T WORK ANY MORE***


The response fields are very useful if you want to make HTTP-related things, like cookies or auto-refresh.
To modify them from a route function, you must return a table as second return, containing the fields values.

If you want to use cookies, you can do something like this:
```
addRoute("/cookie/",function(header)
  local text = ""
  if not header["Cookie"] then
    print("Creating the cookie")
    text = "Created a cookie with your IP address"
  else
    print(header["Cookie"])
    if header["Cookie"]:sub(4,-1) == header.ip then
      text = "You have the same IP address"
    else
      text = "You don't have the same IP address"
    end
  end
  return text, {["Set-Cookie"]=("IP="..header.ip)}
end
)
```
`Cookie` and `Set-Cookie` are standard fields in HTTP. Here, the code send a cookie to the client, containing his IP address. This function checks if a cookie is present and compare it's content with the actual IP address of the client, and send back a cookie containing the new address.

WARNING: cookie handling will be modified.