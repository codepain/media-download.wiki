# The listener

Downloading some media files from a web page consists of several steps, each of them producing certain events. The events are propagated along a listener chain, bubbling up, a little like the events in JavaScript.

An event has several properties, which can help to process only those you are interested in:
* A type
* A source, which can be modified while bubbling up
* The original source
* An optional object, which can be seen as parameter of the event

## Which events get sent?

It depends on the phase of the download process.

### Reading the web page

During this step the web page gets read and interpreted. Sometimes even more requests get sent as they are necessary to get the media files, like fetching information about a track. In this phase the following event types are sent:
* ```READER_STATUS```: The status changed somehow, like making a request
* ```SUB_ITEMS_FOUND```: All items of a bundle were found, like all tracks of an album
* ```ITEM_DISQUALIFIED```: An item could be read, but will not be downloaded, because it somehow disqualified (for example you can exclude compilations)

### Download the media files

During this phase the gathered media files are downloaded. This usually happens using numerous threads to speed up the download process. The following events can occur:
* ```DOWNLOAD_PROGRESS```: In certain intervals this event gets sent, the parameter object contains the progress of the download so far
* ```DOWNLOAD_FINISHED```: The download finished (surprise ....)

### Saving the media files on the disk

After the download succeeded, the media file can be saved:
* ```SAVE_START```: The save process starts
* ```SAVE_FINISHED```: The file has been saved

Please note that it can happen, that more than one file gets saved for a single media file, for example the album cover art.

### Oops, something bad happened

In each of the above phases an error can occur. The listener is also informed about this inconvenience, using the event type ```ERROR```.

## Hook into the listener chain

There are several places you can hook into the listener chain. The outermost (or top) location would be to hook into the reader:
```java
MediaDownload.connect(url).listener(myListener).read();
```
At this location you get notified of all events, as downloading and saving are "below" that point.

To only get notified about download and save events, hook into the listener chain a little later:
```java
MediaDownload.read(url).download().listener(myListener).start();
```

Hooking solely into the save process gets a bit more complicated:
```java
MediaDownload.read(url).download().start().whenFinished(downloadItem ->
  {
    downloadItem.listener(myListener).save(saveOptions);
  }
);
```

## Constructing a listener

You can do any black magic and voodoo you want in your listener. Just two examples.

### The gossip

If you just want to log anything, you could use the following listener:
```java
MediaDownload.[insertStuffHere].listener(event ->
  {
    System.out.println(event.type() + ": " + event.source() + " / " + event.eventObject());
  }
);
```

### But I just want errors

You can always filter those events that are really of interest:
```java
MediaDownload.[insertStuffHere].listener(event ->
  {
    if (EventType.ERROR.equals(event.type)) {
      weAreDefinetelyScrewed();
    }
  }
);
```