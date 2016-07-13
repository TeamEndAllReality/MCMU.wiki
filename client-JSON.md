The client json (should be named mod-repo.json) lists whether or not this is being run on a server / client and also the pack URL.

ex
```json
{
   "URL": "\<Link to the pack's JSON\>",
   "Side": "\<If this is a server install then this should be 'server' else it should be 'client'\>"
}```
Note that there is no trailing comma after side in the example, GSON will yell at you if you put one there.