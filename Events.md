These are the available event triggers you can use with node-irc. node-irc is an extended version of EventEmitter made in such a way that it should be straightforward to use it for anyone.

### ircClient.on('ready', function () {});
Main shit. This is what defines what you should do right after the client has been connected successfully. Joining channels should be favored to be used here.

```
var client = new ircClient(server, port, nick, fullname);
client.on('ready', function () {
  client.join('#Node.js');
});

### ircClient.on('CHANMSG', function (data) {]);
