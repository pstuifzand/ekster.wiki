


    // Load
    SETNX "channel_sortorder_notifications", 1

    DEL "channels"

    SADD "channels", uid
    SETX "channel_sortorder_"+uid, 99999


    // ChannelsGetList
    SORT "channels" BY "channel_sortorder_*", ASC


    // ChannelsDelete
    SREM "channels", uid
    DEL "channel_sortorder_"+uid

    // TimelineGet
    channelKey = "zchannel:%s:posts", channel
    items = ZRANGEBYSCORE channelKey afterScore beforeScore LIMIT 0 20 WITHSCORE

        // for item in items
        HGET itemId, "Data"

    // MarkRead
    channelReadKey = "channel:%s:read", channel
    SADD channelReadKey, itemIds
    channelKey = "zchannel:%s:posts"
    ZREM channelKey, itemIds


    // channelAddItem
    channelKey = "channel:%s:posts"
    zchannelKey = "zchannel:%s:posts"

    item = {
		ID:        item.ID,
		Published: item.Published,
		Read:      item.Read,
		Data:      data,
    }

    itemKey = "item:%s", item.ID
    HMSET itemKey, item

	readChannelKey := "channel:%s:read", channel
    isRead = SISMEMBER readChannelKey, itemKey
    if isRead return

    SADD channelKey, itemKey
    ZADD zchannelKey, (published as unixtime), itemKey

    unread = ZCARD zchannelKey

