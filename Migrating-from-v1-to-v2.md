Releasing a new major version took me very long time so a very well explained migration guide deserves to be written.
I'm very happy presenting you the v2 of `sub37`. This release focused mostly on the introduction to the support of TTML as an adapter and adding support for its demands in the protocols, other than improving what was already there.

## For consumers

If you are a consumer of the library, there aren't very much breaking changes for you.

A new `.connect()` method has been added to `@sub37/caption-renderer` in order to made automatic the linking of events listeners.
This doesn't deprecate the current usage of event listeners but make their handling easier and automatic. In fact, `.connect()` includes support to two new events added in this version: `USER_PAUSE` and `USER_RESUME`. They are mostly needed for animation running synchronization with play and pause of the video tag.

## For Adapters author

Adapter protocol changed a lot. I warned you.

#TODO