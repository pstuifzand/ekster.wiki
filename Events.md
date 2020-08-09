# Ekster Events

I started building an events backend for Ekster. With the events it becomes possible to send realtime updates of the state of the service. 

## New item events `new item`
The first event that is used is the "new item" event. This is send when an item is added to a channel. Currently the only information that is send is the item encoded as json, but the channel is also needed to know where the item should be shown.

### Use case

#### Showing realtime updates in the Reader

When new items are added to the server, an event is send to the clients. The client could then add the item in realtime to the feed.

#### Filtering items before they are added to the system

A use case could be a external system that judges all incoming items. It becomes possible to implement filtering of the items. This would need a way to send the item back to the server, with a channel uid.

## New item in channel events ` new item in channel`

## New channel events ` new channel`

## Update channel events ` update channel`

## Update channel events ` delete channel`

## Problems with server-sent-events

### `EventSource` is not really supported by browsers

* No support for HTTP headers, so Bearer token can't be sent


