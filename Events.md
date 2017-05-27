### Example

```golang
package myevent

import "time"

type MyEvent struct {
	event.Base
	Interval int `json:"input"`
}

func init() {
	event.Register(new(MyEvent ))
}

func (e *MyEvent ) Describe() string {
	return "An example event"
}

func (e *MyEvent ) Listen() error {
	for range time.NewTicker(e.Interval * time.Second) {
                e.Trigger()
        }
}
```