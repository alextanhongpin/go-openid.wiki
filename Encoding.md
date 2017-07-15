The `Authorization` header consist of the bearer type and the token. The token is composed of `client_id` and `client_secret` that is base64 encoded in the following format:

```
Authorization: Basic czZCaGRSa3F0Mzo3RmpmcDBaQnIxS3REUmJuZlZkbUl3

where

token = czZCaGRSa3F0Mzo3RmpmcDBaQnIxS3REUmJuZlZkbUl3

and

token = base64encode(client_id:client_secret)
```

```golang
package main

import (
	"encoding/base64"
	"fmt"
)

func main() {
	msg := "Hello, 世界"
	encoded := base64.StdEncoding.EncodeToString([]byte(msg))
	fmt.Println(encoded)
	decoded, err := base64.StdEncoding.DecodeString(encoded)
	if err != nil {
		fmt.Println("decode error:", err)
		return
	}
	fmt.Println(string(decoded))
}
```
