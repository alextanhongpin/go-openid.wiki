## Setting a cookie

```golang
import "net/http"

func someHandler (w http.responseWriter, r *http.Request) {
  // ...
  expiration := time.Now().Add(365 * 24 * time.Hour)
  cookie := http.Cookie{Name: "Auth", Value: "your_auth_token", Expires: expiration}
  http.SetCookie(w, &cookie)
}
```
## Getting a cookie

Should you want to make a fetch request with credentials such as cookies, you should set the credentials of the request to "include".

```js
fetch(url, {  
  credentials: 'include'  
})
```

At the handler for the `url` you specified in the `Fetch API`:

```golang
func anotherHandler (w http.responseWriter, r *http.Request) {
  cookie, _ := r.Cookie("Auth")
  fmt.Fprint(w, cookie)

  // Looping through a range of cookies
  for ckey, cval := range r.Cookies() {
    fmt.Println(ckey, cval)
  }
}
```

## Security

For security purpose, set `httpOnly` and `secure` to true.