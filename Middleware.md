Middlewares are useful for decoupling logic you want to carry out on every routes. For example, as a guard for verifying authenticated users, carry out logging, cache validation etc.

The following examples show how to create a middleware when using the `httprouter` library.
 
```golang
type ContextName string

// We have to define a context name here, else an error will be thrown
const ctxName ContextName = "id"

func middleware(next httprouter.Handle) httprouter.Handle {
  return httprouter.Handle(func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
    // It is possible to pass values from the middleware to the handler through context
    ctx := context.WithValue(r.Context(), ctxName, 12345)

    // Calls the next middleware
    next(w, r.WithContext(ctx), ps)
  })
}

func handler(w http.ResponseWriter, r *http.Request, _ httprouter.Params) {
  reqID := r.Context().Value(ctxName).(int)
  fmt.Fprintf(w, "hello request id: %d", reqID)
}

// Calling the middleware
http.GET(middleware(handler))
```

## Creating Middleware with julienschmidt httprouter.Handle

```go
func StdToJulienMiddleware(next http.Handler) httprouter.Handle {

    return func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
        // do stuff
        next.ServeHTTP(w, r)
    }
}

// Pure "github.com/julienschmidt/httprouter" middleware
func JulienToJulienMiddleware(next httprouter.Handle) httprouter.Handle {

    return func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
        // do stuff
        next(w, r, ps)
    }
}

func JulienHandler() httprouter.Handle {
    return func(w http.ResponseWriter, r *http.Request, ps httprouter.Params) {
        // do stuff
    }
}

func StdHandler() http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // do stuff
    })
}

func main() {
    router := httprouter.New()
    router.POST("/api/user/create", StdToJulienMiddleware(StdHandler()))
    router.GET("/api/user/create", JulienToJulienMiddleware(JulienHandler()))
    log.Fatal(http.ListenAndServe(":8000", router))
}
```

## Middleware with alice

```go
r.GET("/middleware/:id",
  chain(alice.New(
    middlewareOne,
    middlewareTwo,
  ).ThenFunc(finalHandler)))
      
func middlewareOne(next http.Handler) http.Handler {
  return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    // do stuff
    log.Println("At middleware one:start")
    next.ServeHTTP(w, r)
    log.Println("At middleware one:end")
  })
}

func middlewareTwo(next http.Handler) http.Handler {
  return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    // do stuff
    log.Println("At middleware two:start")
    next.ServeHTTP(w, r)
    log.Println("At middleware two:end")
  })
}

// The last chain must be a http.HandlerFunc
func finalHandler(w http.ResponseWriter, r *http.Request) {
  params := r.Context().Value("params").(httprouter.Params)
  w.Write([]byte("Hello world" + params.ByName("id")))
}

```

