CyTube Plus allows administrators enable special chat commands. Currently, following commands are available:

* `!pick` - choosing a random option from a list separated by commas (e.g. _"!choose japan,korea,china"_)
* `!ask` - asking a question with yes/no type answer (e.g. _"!ask Will be this channel popular?"_)
* `!q` - displaying random quote from the list defined by script administator
* `!dice` - rolling dice
* `!roll` - rolling 3-digit number (from 000 to 999)
* `!time` - displaying current time
* `!now` - displaying current playing media
* `!calc` - calculating a math operation (all JavaScript math methods allowed, e.g. _"!calc Math.abs(5-6)"_)
* `!skip` - vote down current media to skip
* `!random` - adding random media if "Channel Database" is enabled
* `!stat` - displaying user chat statistics in current session
* `!memestats` - displaying number of used channel memes by an user
* `!add` - adding a link to the end of playlist (e.g. _"!add http://www.youtube.com/watch?v=nM__lPTWThU"_)

`!pick`, `!ask`, `!calc` and `!add` commands must be followed by space, rest of the message will be treated like arguments of a command (including eventually 2nd and further commands in one chat message).

If enabled, you can use also two commands for chat text speaking:

* `!say` - speaking in english (e.g. _"!say Hello!"_)
* `!mow` - speaking i polish (e.g. _"!mow W Szczebrzeszynie chrząszcz brzmi w trzcinie."_)

As above, both of them must be followed by space and a requested text to speak.