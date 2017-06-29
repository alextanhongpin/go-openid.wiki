We use a validator package to reduce boilerplate codes when validating fields (required, min, max, enums). This is particularly useful since every request/response should be validated.

```golang
import "gopkg.in/go-playground/validator.v9"

// use a single instance of Validate, it caches struct info
var validate *validator.Validate

func main() {
    validate = validator.New()
    a := Email{Gender: "male", Value: "john.doe@mail.com"}
    err := validate.Struct(a)
    if err != nil {
        fmt.Println("error: " + err.Error())
    }
}
```