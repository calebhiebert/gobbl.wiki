The console integration is a simple bot mode that uses the console for user input and responses. You can get started with a console integration by using the following code:

```go
func main() {
	gobblr := gbl.New()
	gobblr.Use(gbl.RequestExtractionMiddleware())

	// Add a simple middleware that will send an echo response
	gobblr.Use(func(c *gbl.Context) error {

		// When using the console integration, the context R (response) object
		// we need to cast it so we can use it's functions
		basicResponse := c.R.(*gbl.BasicResponse)

		// The console integration BasicResponse object has a
                // Text() method that adds one line of text to the response
		// You can add as many lines as you want
		// Add a text message to the output
		basicResponse.Text(fmt.Sprintf("Echo: %s", c.Request.Text))

		// Add another line just for fun
		basicResponse.Text("I am another line of text")

		return nil
	})

	ci := gbl.ConsoleIntegration{}
	ci.Listen(gobblr)
}
```