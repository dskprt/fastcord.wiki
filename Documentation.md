- [Fastcord](#fastcord)
- [Events](#events)
  - [Event types](#event-types)
- [Embeds](#embeds)
  - [How to create a custom embed?](#how-to-create-a-custom-embed)
- [Activities](#activities)
  - [How to create a custom activity?](#how-to-create-a-custom-activity)
- [Discord Objects](#discord-objects)
  - [Activity](#activity)
  - [Attachment](#attachment)
  - [Channel](#channel)
  - [Embed](#embed)
  - [Emoji](#emoji)
  - [Guild](#guild)
  - [Message](#message)
  - [Presence](#presence)
  - [Reaction](#reaction)
  - [Role](#role)
  - [User](#user)

# Fastcord
```python
class fastcord.Fastcord(token, verbose=False)
```  
Used to create a Fastcord instance to interact with the Discord API  

### **Arguments**
  - **token** ([str](https://docs.python.org/3/library/stdtypes.html#str))  
    The Discord application token.
  - **verbose** [Optional] ([bool](https://docs.python.org/3/library/functions.html#bool))  
    Defaults to `False`. When set to `True`, the application will log all messages sent by the websocket.

### **Fields**  
`token` ([str](https://docs.python.org/3/library/stdtypes.html#str))  
The current bot token.

`verbose` ([bool](https://docs.python.org/3/library/functions.html#bool))  
Whether or not the application should log all the messages sent by the websocket.

`ws` (websocket.WebSocketApp)  
The websocket that is used to communicate with the Discord gateway.

### **Methods**  
`run()`  
Starts the websocket.

`change_presence(presence)`  
Changes the bots presence. Used to change the bot's status and/or activity.

  - **Arguments**
    - **presence** ([fastcord.Presence](#presence))  
    The presence that should be changed to.

`change_activity(activity)`  
Changes the bots activity.

  - **Arguments**
    - **activity** ([fastcord.Activity](#activity))  
    The activity that should be changed to.

`get_user(user_id)` ([fastcord.User](#user))  
Gets a Discord user by their ID.

  - **Arguments**
    - **user_id** ([int](https://docs.python.org/3/library/functions.html#int))  
    The users ID.

`get_guild(guild_id)` ([fastcord.Guild](#guild))  
Gets a Discord guild by its ID.

  - **Arguments**
    - **guild_id** ([int](https://docs.python.org/3/library/functions.html#int))  
    The guilds ID.

`get_channel(channel_id)` ([fastcord.Channel](#channel))  
Gets a Discord channel by its ID.

  - **Arguments**
    - **channel_id** ([int](https://docs.python.org/3/library/functions.html#int))  
    The channels ID.

# Events
How to use events:
```python
import fastcord

bot = fastcord.Fastcord(TOKEN)

@bot.on_event(EVENT_TYPE)
def on_some_event(ARGS?):
    # do something

bot.run()
```

### Event types
`message`
Called when a message is sent.
   - **Arguments**
     - ([fastcord.Message](#message))  
     The message.

`ready`
Called when the bot is ready.

# Discord Objects
Note: Discord objects **SHOULD NOT** be created manually! *(except for Activity, Presence and Embed)*  
  
## Activity  
```python
class fastcord.Activity(name=None, _type=None, fastcord=None, obj=None)
```

### Arguments
  - **name** ([str](https://docs.python.org/3/library/stdtypes.html#str))
    The activity's name.  
  - **_type** ([fastcord.ActivityType](https://github.com/dskprt/fastcord/blob/master/fastcord/objects/activity.py#L50))
    The activity's type. Can be one of the following:  
    `fastcord.ActivityType.GAME`  
    `fastcord.ActivityType.STREAMING`  
    `fastcord.ActivityType.LISTENING`  
    `fastcord.ActivityType.CUSTOM`  
  - **fastcord** ([fastcord.Fastcord](https://github.com/dskprt/fastcord/blob/master/fastcord/fastcord.py#L18))
    The Fastcord instance. When set to `None` a new object for creating a custom Activity will be made instead.  
  - **obj** ([dict](https://docs.python.org/3/library/stdtypes.html#dict))
    The activity JSON object. When set to `None` a new object for creating a custom Activity will be made instead.  

### Fields
`activity` ([dict](https://docs.python.org/3/library/stdtypes.html#dict))
The activity's JSON object.  

`_name` ([str](https://docs.python.org/3/library/stdtypes.html#str))
The activity's name.  

`_type` ([fastcord.ActivityType](https://github.com/dskprt/fastcord/blob/master/fastcord/objects/activity.py#L50))
The activity's type.  

`_url` ([str](https://docs.python.org/3/library/stdtypes.html#str))
The activity's URL. Only applies to `Streaming` type activities.  

### Methods
`name(name)`  
Sets the Activity's name.

  - **Arguments**
    - `name` ([str](https://docs.python.org/3/library/stdtypes.html#str))
    The new activity's name.  

`type(activity_type)`  
Sets the Activity's type.

  - **Arguments**
    - `activity_type` ([fastcord.ActivityType](https://github.com/dskprt/fastcord/blob/master/fastcord/objects/activity.py#L50))
    The new activity's type. Can be one of the following:  
    `fastcord.ActivityType.GAME`  
    `fastcord.ActivityType.STREAMING`  
    `fastcord.ActivityType.LISTENING`  
    `fastcord.ActivityType.CUSTOM`  

`url(url)`  
Sets the activity's URL. Only applies to `Streaming` type activities.

  - **Arguments**
    - `url` ([str](https://docs.python.org/3/library/stdtypes.html#str))
    The new activity's URL.  

## Attachment
```python
class fastcord.Attachment(fastcord, obj)
```

### Arguments
  - **fastcord** ([fastcord.Fastcord](https://github.com/dskprt/fastcord/blob/master/fastcord/fastcord.py#L18))
    The Fastcord instance.  
  - **obj** ([dict](https://docs.python.org/3/library/stdtypes.html#dict))
    The attachment JSON object.  

### Fields
`id` ([int](https://docs.python.org/3/library/functions.html#int))
The attachment's id.  

`name` ([str](https://docs.python.org/3/library/stdtypes.html#str))
The attachment's name.  

`url` ([str](https://docs.python.org/3/library/stdtypes.html#str))
The attachment's URL.  

## Channel
```python
class fastcord.Channel(fastcord, obj)
```

### Arguments
  - **fastcord** ([fastcord.Fastcord](https://github.com/dskprt/fastcord/blob/master/fastcord/fastcord.py#L18))
    The Fastcord instance.  
  - **obj** ([dict](https://docs.python.org/3/library/stdtypes.html#dict))
    The channel JSON object.  

### Fields
`id` ([int](https://docs.python.org/3/library/functions.html#int))
The channel's id.  

`type` ([fastcord.ChannelType](https://github.com/dskprt/fastcord/blob/master/fastcord/objects/channel.py#L57))
The channel's type.  

`nsfw` ([bool](https://docs.python.org/3/library/functions.html#bool))
Whether or not that channel is marked as NSFW.  

`name` ([str](https://docs.python.org/3/library/functions.html#str))
The channel's name.  

`slowmode` ([int](https://docs.python.org/3/library/functions.html#int))
The amount of time in seconds a user has to wait before sending another message to the channel.  

`owner` ([fastcord.User](https://github.com/dskprt/fastcord/blob/master/fastcord/objects/user.py#L6))
The owner of the DM. Only applies to `DM` type channels.  

`guild` ([fastcord.Guild](https://github.com/dskprt/fastcord/blob/master/fastcord/objects/guild.py#L4))
The guild to which this channel belongs to.  

### Methods
`send(content=None, embed=None, file=None, filename="file")`  
Send a message to the channel.

  - **Arguments**
    - `content` ([str](https://docs.python.org/3/library/functions.html#str))
    The message contents. Defaults to `None`.  
    - `embed` ([embed](https://github.com/dskprt/fastcord/blob/master/fastcord/objects/embed.py#L5))
    The embed that should be sent with the message. Defaults to `None`.  
    - `file` ([bytearray](https://docs.python.org/3/library/functions.html#func-bytearray))
    The file that should be sent with the message. Defaults to `None`.  
    - `filename` ([str](https://docs.python.org/3/library/functions.html#str))
    The file name. Should be changed with the appropriate extension for the file changed. Defaults to `file`. 

## Embed
```python
class fastcord.Embed(fastcord=None, obj=None)
```

### Arguments
  - **fastcord** ([fastcord.Fastcord](https://github.com/dskprt/fastcord/blob/master/fastcord/fastcord.py#L18))
    The Fastcord instance. When set to `None` a new object for creating a custom Embed will be made instead.  
  - **obj** ([dict](https://docs.python.org/3/library/stdtypes.html#dict))
    The embed JSON object. When set to `None` a new object for creating a custom Embed will be made instead.  
## Emoji
## Guild
## Message
## Presence
## Reaction
## Role
## User