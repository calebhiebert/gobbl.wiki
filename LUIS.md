# LUIS

Here is a small code snippet showing you how to use the LUIS integration

```go
func main() {

	// Create a new LUIS instance, this will store everything needed to access LUIS
	// This will return an error if the subscription-key query parameter is missing
	// Replace LUIS_ENDPOINT with your actual LUIS endpoint, it should look something like this:
	// https://westus.api.cognitive.microsoft.com/luis/v2.0/apps/8571d5ae-decc-4418-b65a-389thicc0318?subscription-key=4f0ede1d23184c4493a9bab9e3d2f56e
	louie, err := luis.New("LUIS_ENDPOINT")
	if err != nil {
		panic(err)
	}

	// Create a new bot
	gobblr := gbl.New()

	gobblr.Use(gbl.UserExtractionMiddleware())
	gobblr.Use(gbl.RequestExtractionMiddleware())
	gobblr.Use(luis.LUISMiddleware(louie))

	gobblr.Use(func(c *gbl.Context) error {

		// The LUIS integration will set the "intent" flag equal to the name of the top scoring intent
		intent := c.GetFlag("intent").(string)

		// The LUIS integration will also store the entire result in the "luis" flag
		luisResult := c.GetFlag("luis").(*luis.LUISResponse)

		fmt.Printf("LUIS\n%+v\n", luisResult)

		// If this looks weird, check out the page about the Console integration
		c.R.(*gbl.BasicResponse).Text(fmt.Sprintf("The intent is: %s", intent))

		return nil
	})

	ci := gbl.ConsoleIntegration{}
	ci.Listen(gobblr)
}

```