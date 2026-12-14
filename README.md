# waitfor-mongodb

Wait for a MongoDB primary with [waitfor v2](https://github.com/go-waitfor/waitfor).
The integration supports both `mongodb://` and `mongodb+srv://` connection strings.

## Installation

Go 1.26 or later is required.

```sh
go get github.com/go-waitfor/waitfor-mongodb/v2
```

When upgrading, add `/v2` to both imports and handle the error returned by
`waitfor.New`. Applications using waitfor v1 can keep their original imports.

## Quick start

```go
package main

import (
	"context"
	"log"
	"time"

	"github.com/go-waitfor/waitfor-mongodb/v2"
	"github.com/go-waitfor/waitfor/v2"
)

func main() {
	runner, err := waitfor.New(mongodb.Use())
	if err != nil {
		log.Fatal(err)
	}

	err = runner.Test(
		context.Background(),
		[]string{"mongodb://localhost:27017/my-db"},
		waitfor.WithAttempts(5),
		waitfor.WithInterval(time.Second),
		waitfor.WithMaxElapsedTime(30*time.Second),
	)
	if err != nil {
		log.Fatal(err)
	}
}
```

Each attempt connects, pings the primary and disconnects. The elapsed limit
covers the entire wait. Use the returned wait error for diagnostics because
it omits URL credentials and query values.
