# ARCLib's Giant Net Messages!

You know that the default GMod net messages have a 64KB limit, right? Well, ARCLib has something called "Giant Net Messages"! These have a size limit of about 12MB! Here is how to use it.

Step 1: Register it.
* Call `ARCLib.RegisterBigMessage(name,chunksize,chunklimit,serverToClientOnly)` on the server
  * name: The unique identifier for the message. (Case sensitive)
  * chunksize: How big each 'chunk' will be in bytes. Default is 8192. You can go higher, but in my tests the player tends to lag if it is
  * chunklimit: This will be the maximum amount of chunks each of your giant message can have. Your total message size will be `chunksize * chunklimit`
  * serverToClientOnly: If this is set to true, the client will not be able to send a message with the specified name to the server

Now, when you're sending or receiving messages, here are some enumerations you gotta know. The numbers are for reference purposes only, please use the actual names

```
ARCLib.NET_COMPLETE = 0 -- The sending and/or receiving is complete
ARCLib.NET_DOWNLOADING = 1 -- The Receiver is getting a message, but it hasn't completed yet.
ARCLib.NET_DOWNLOADING_ERROR = 3 -- The Receiver detected that the sender's message is invalid
ARCLib.NET_DOWNLOADING_ERROR_MISMATCH = 4 -- The Receiver received a chunk in the incorrect order.
ARCLib.NET_DOWNLOADING_ERROR_LENGTH = 5 -- The Receiver detected that the sender is trying to send chunks more than the message's chunk limit
ARCLib.NET_DOWNLOADING_ERROR_LENGTH_MISMATCH = 6 -- The Receiver received a chunk with a length that it didn't expect
ARCLib.NET_UPLOADING = 9 -- The Sender is sending a message, but it hasn't completed yet.
ARCLib.NET_UPLOADING_ERROR = 10 -- Unused
ARCLib.NET_UPLOADING_ERROR_MISMATCH = 11 -- The Receiver said that it got a chunk that the sender didn't send yet.
ARCLib.NET_UPLOADING_ERROR_LENGTH = 12 -- The message is too long to send
ARCLib.NET_UPLOADING_ERROR_LENGTH_MISMATCH = 13 -- The Receiver said that it got a chunk that the sender didn't yet.
```

Step 2: Send the message!
* Call `ARCLib.SendBigMessage(name,msg,player,function(err,per) end)`
  * name: The unique identifier for the message. (Case sensitive)
  * msg: a string containing your lotsatext, this can contain binary data.
  * player: The player to send the big message to. If you're calling this from the client, leave it nil
  * callback: a function that will be called while the message is being sent.
    * err: The current status of the net message. This will be `ARCLib.NET_COMPLETE` once it's sent
    * per: If `err == ARCLib.NET_UPLOADING`, this will show the progress of the upload as a value between 0 and 1.

Step 3: Receive the message
* Call `ARCLib.ReceiveBigMessage(name,function(err,per,msg,ply) end)`
  * name: The unique identifier for the message. (Case sensitive)
  * callback: The function that is called when the message is received
    * err: The current status of the net message. This will be `ARCLib.NET_COMPLETE` once it's sent
    * per: If `err == ARCLib.NET_DOWNLOADING`, this will show the progress of the download as a value between 0 and 1.
    * msg: If `err == ARCLib.NET_COMPLETE`, this will be the string that was received.
    * ply: The player who sent the message (will be nil if sent to the client)