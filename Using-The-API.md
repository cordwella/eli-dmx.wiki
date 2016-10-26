ELi-DMX controls the lights by using an internal HTTP based API.

While currently there are no controls for accessing or changing the database in this API, it can be used to control all of the lighting fixtures using pre-recorded scenes, stacks and channels.

ELi-DMX gives priority to the last given signal, so if you start a scene or a stack with channel 1 in it (IE channel 1 set to 100), and then send a request to change channel 1 to 0 it will do this even if there was a fadetime set for the scene or stack change.

## Changing a Channel's value
** http://{server url & port number}/api/channel/{channel id}/value/{value}_/fade/{fadetime}_ **  

Channel ID is the id of the channel in the database,** not the DMX port number**.  
Value is an integer from 0 - 255, where 0 is off and 255 is fully on.  
Fade time is an optional extra, where fade time is the time in milliseconds for the channel to reach the value.


The site returns a JSON array with how it is going to update the lights. None means that this process will not change it and a number means what it is going to change it to.

## Changing a Scene's value
**http://{server url & port number}/api/scene/{scene id}/value/{value}_/fade/{fadetime}_**  

Scene ID is the id of the scene in the database, not the DMX port number.  
Value is an integer from 0 - 255, where 0 is off and 255 is fully on. (The value of individual channels will scale depending on this value.)  
Fade time is an optional extra, where fade time is the time in milliseconds for the scene to reach the value.  

The site returns a JSON array with how it is going to update the lights. None means that this process will not change it and a number means what it is going to change it to.

## Changing a Stack's value
**http://{server url & port number}/api/channel/{channel id}/value/{value}_/fade/{fadetime}_**

Scene ID is the id of the scene in the database, not the DMX port number.
Value is an integer from 0 - 255, where 0 is off and 255 is fully on. (The value of individual scenes and channels will scale depending on this value.)

Fade time is an optional extra, where fade time is the time in milliseconds for the channel to reach the value.

## Changing a stack while it is running.
While a stack is running you can change it's BPM, and it's fadetime (note the fadetime will only shift the next acting scene in the stack).

### Fadetime
**http://{server url & port number}/api/fade/{fadetime}**

Fadetime is a time in milliseconds (int)

### Beats Per Minute
**http://{server url & port number}/api/bpm/{bpm}**
BPM is an int of the number of beats per minute
(This tends to be a bit buggy so don't rely on it).

# Finding Scene, Stack and Channel IDs
From the main page of the web app, click the edit button for the scene, stack or channel you are looking for. The ID will be the number at the end of the URL.
An api call to get this data is in the works.