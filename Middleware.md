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