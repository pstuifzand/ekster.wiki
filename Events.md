With events, it becomes possible to send realtime updates of the state of the service. 

## New item events `new item`

The first event that is used is the "new item" event. This is sent when an item is added to a channel. Currently, the only information that is sent are the item and the channel encoded as JSON. The item was added to this channel, so that is sent as well.

### Use cases

#### Showing realtime updates in the Reader

When new items are added to the server, an event is sent to the clients. The client could then add the item in realtime to the feed.

#### Filtering items before they are added to the system

Another use case could be an external system that judges all incoming items. It becomes possible to implement the filtering of the items. This would need a way to send the item back to the server, with a channel uid.

## New item in channel events `new item in channel`

When an item is added to a channel, we also sent an update of the channel itself.

## New channel events `new channel`

When a channel is added.

## Update channel events `update channel`

When the name of a channel is updated.

## Update channel events `delete channel`

When a channel is deleted.

## Problems with server-sent-events

### `EventSource` is not really supported by browsers

* No support for HTTP headers, so Bearer token can't be sent


