The messenger integration is split up into 2 parts, the first part is setting up the integration, the second part is sending responses.

Here is a code snippet showing how to set up the integration

```go
func main() {

	// Create a new bot
	gobblr := gbl.New()

	// First, create a messenger API
	// The messenger api takes one argument, your page access token
	mapi := fb.CreateMessengerAPI("PAGE_ACCESS_TOKEN")

	// Using the API, create an integration
	mi := fb.MessengerIntegration{
		API:         mapi,
		VerifyToken: "frogs",
	}

	// Apply the UserExtractionMiddleware, this is a built in middleware that will extract the user object
	// from any facebook webhooks
	gobblr.Use(gbl.UserExtractionMiddleware())

	// Apply the RequestExtractionMiddleware, this is a built in middleware that will extract a bit of text
	// from facebook webhook requests
	gobblr.Use(gbl.RequestExtractionMiddleware())

	// This is a facebook specific middleware, it will mark the user's message as seen in the chat
	// it does this in a goroutine to avoid slowing down the response process
	gobblr.Use(fb.MarkSeenMiddleware())

	// Create a very simple echo middleware
	gobblr.Use(func(c *gbl.Context) error {

		// CreateResponse is a helper that will create a new response object and add it to the context for you
		// the facebook integration uses this object to respond to webhook requests
		r := fb.CreateResponse(c)

		// The response object has a Messages parameter, this contains an array of messages to send to the client
		// To add a message, simply append it to the Messages slice
		r.Messages = append(r.Messages, fb.OutgoingMessage{
			Text: fmt.Sprintf("Echo: %s", c.Request.Text),
		})

		return nil
	})

	// The facebook integration comes with it's own webhook server
	// This uses go's built in http library, to avoid adding dependencies, and to keep everything speedy
	// Avoid setting the usual Handler parameter, because the integration overwrites it
	mi.Listen(&http.Server{
		Addr: ":8080",
	}, gobblr)
}
```

Here is another snippet with some more advanced response usage

```go
func main() {
	gobblr := gbl.New()
	mapi := fb.CreateMessengerAPI("EAAZAvvenM0E8BAICYuNobUdiSM7t50rDxsZC6jFZAebXS1NzI8pfFO1CHLFR7uCikPRpRPXZAEk9k3Y1OZAUCzaEYm6bv9njCbZC4X6ZB7228J4y2gGTxTh2SzAjhn94W79mHetG6VzVMJlIaYPkBU9Vwyk3Yrfjl4K9qfgcZCo63i00DVt7fLjV")

	mi := fb.MessengerIntegration{
		API:         mapi,
		VerifyToken: "frogs",
	}

	gobblr.Use(gbl.UserExtractionMiddleware())
	gobblr.Use(gbl.RequestExtractionMiddleware())
	gobblr.Use(fb.MarkSeenMiddleware())

	gobblr.Use(func(c *gbl.Context) error {

		r := fb.CreateResponse(c)

		// The response object has a Messages parameter, this contains an array of messages to send to the client
		// To add a message, simply append it to the Messages slice
		r.Messages = append(r.Messages, fb.OutgoingMessage{
			Text: fmt.Sprintf("Echo: %s", c.Request.Text),
		})

		// In order to send another message, we must simple append another Message struct to the response object
		r.Messages = append(r.Messages, fb.OutgoingMessage{
			Text: "This is a second message",
		})

		// You can alter the "typing time", or how long the bot will appear to be typing
		// with the property of the response object
		// NOTE: the length of the MinTypingTime slice must be either 0, 1, or equal to the number of messages
		r.MinTypingTime = []time.Duration{5 * time.Second}

		// You can adjust the specific time it takes to type each message by adding more entries in the slice
		// each entry in the slice corresponds to 1 message
		r.MinTypingTime = []time.Duration{1 * time.Second, 20 * time.Millisecond}

		// Finally, the response object also has a QuickReplies property
		// this is a slice of QuickReply objects that will be added to the last message of the Messages slice
		r.QuickReplies = append(r.QuickReplies,

			// There are a number of quick reply helpers for common facebook quick reply types
			fb.QuickReplyEmail, fb.QuickReplyLocation, fb.QuickReplyPhoneNumber,

			// As well as custom text quick replies
			fb.QuickReply{ContentType: "text", Title: "Example", Payload: "TESTING"})

		return nil
	})

	mi.Listen(&http.Server{
		Addr: ":8080",
	}, gobblr)
}
```