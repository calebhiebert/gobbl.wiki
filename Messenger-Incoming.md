The messenger integration sets some flags depending on what type of message is received

### Event Types

The integration will always set the flag `fb:eventtype`. It can be one of the following values
- `quickreply` - _When the user clicks on a quickreply button_
- `message` - _When the user sends a text message_
- `payload` - _When the user clicks a button or something on the persistent menu_
- `referral` - _When the user receives a referral_
- `coordinates` - _When the user sends the location via a location quickreply_
- `attachment` - _When the user sends an image or file_