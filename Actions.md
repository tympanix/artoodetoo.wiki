### Example
The following is an example of an action which computes the sum of two numbers `A` and `B`.
```golang
package myaction

type MyAction struct {
	A   int `io:"input"`
	B   int `io:"input"`
	Sum int `io:"output"`
}

func init() {
	unit.Register(new(MyAction))
}

func (a *MyAction) Describe() string {
	return "An example action"
}

func (a *MyAction) Execute() {
	a.Sum = a.A + a.B
}
```
Input for the action is noted by the `io:"input"` tag, output by the `io:"output"` tag.