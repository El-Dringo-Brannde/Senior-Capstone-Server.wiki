## sockets.js
--------

### Usage 
``` javascript 
 
```

### Description 
- Handles the sockets and contains functions when working with room and a life cycle hook running web socket server on port 3002.

### Inherits 
-None
### Inherited Functions
- none 

### Constructor Arguments 
- None

## Functions 
 - ### `getRoom(id)`
   - #### Parameters
     - `id` : specified id for room
   - #### Description 
     - Will search for room and return, and can add room.
   - #### Returns 
     - Returns room

 - ### `newRoom(id)`
   - #### Parameters
     - `id` : specified id for room
   - #### Description 
     - Will add a new room.
   - #### Returns 
     - Nothing, but new room created.

 - ### `findRoom(id)`
   - #### Parameters
     - `id` : specified id for room
   - #### Description 
     - Searches for room that matches the specified id.
   - #### Returns 
     - Returns rooms array.
