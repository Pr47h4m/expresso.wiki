Expresso Roadmap

<details>
<summary>
Q: how easy developing experience can expresso provide
</summary>

A: This easy 👇🏻
```(go)
// Hello World example
package main

import (
	"fmt"
	"net/http"

	"github.com/pr47h4m/expresso"
)

func main() {
	app := expresso.NewApp()

	app.GET("/hello", HelloWorld)

	app.ListenAndServe(":80")
}

func HelloWorld(req *expresso.Request, res expresso.Response) {
	data := expresso.JSON{
		"status": "success",
		"data":   "Hello world",
	}
	res.Send(data)
}
```

</details>
