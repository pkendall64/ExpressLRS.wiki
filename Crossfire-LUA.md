# Command Communication

Crossfire command have a status byte, which is also uses in the parameter write.

0. Stopped
1. Start
2. Running
3. Confirmation
4. Confirmed
5. Stop
6. Poll

Each parameter write is responded to with a single chunk of the parameter with updated status.
Writes of 1-5 set the update the status record with a new status value and, optionally, an updated info message and respond with the first chunk of the updated status record.
The script then sends _Poll_ commands which respond with subsequent chunks from the previously updated status record. If all previous chunks have been returned then the poll asks for a new status update the first chunk of the new status is returned. 

# Workflows

Commands start in the _Stopped_ (0) state.
There are 2 main workflows.

## Simple Workflow
1. LUA sends a _Start_ (1) command
2. The action is performed and the status is updated to _Running_ (2), this first chunk of the status is returned
3. LUA **loops** sending _Poll_ messages if there are more chunks required, and the next chunk is returned
4. If the status returned is _Stopped_ (0) then finish.
5. If the user presses **Return** LUA sends a _Stop_ (5) and the status is reset to 0 and first chunk returned, go back to 3
6. After the timeout period (ms) LUA sends a _Poll_ message, the status is updated and the first chunk returned, go back to 3

![Simple Workflow](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/pkendall64/ExpressLRS/Crossfire-LUA-Simple.md)

## Confirmation Workflow

1. LUA sends a _Start_ (1) command
2. status is updated to _Confirmation_ (3), this first chunk of the status is returned
3. LUA **loops** sending _Poll_ messages if there are more chunks required, and the next chunk is returned
4. User selects confirm on screen or cancels
   1. Cancelled
      1. LUA sends a _Stop_ (5) command
      2. The action is performed and the status is updated to _Stopped_ (0), this first chunk of the status is returned
   2. Confirmed
      1. LUA sends a _Confirmed_ (4) command
      2. The action is performed and the status is updated to _Running_ (2), this first chunk of the status is returned
      3. LUA **loops** sending _Poll_ messages if there are more chunks required, and the next chunk is returned
      4. If the status returned in _Stopped_ (0) then finish.
      5. After the timeout period (ms) LUA sends a _Poll_ message, the status is updated and the first chunk returned, go back to 'c' above.

![Confirmation Workflow](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/pkendall64/ExpressLRS/Crossfire-LUA-Confirmation.md)

# Example 
 
## User selects 'Bind'

| LUA | Module |
| --- | --- |
| Send `START` | |
| | set status to `Running`, and sends chunk 0 (assuming 3 chunks) |
| 1) Sends `Poll` | |
| | sends chunk 1 of previous status |
| Sends `Poll` | |
| | sends chunk 2 of previous status |
| last chunk received and status not `Stopped` so wait for user to press RTN or 200ms (timeout) | |
| If timeout then back to 1) | |
| If user hit RTN | |
| Send `Stop` | |
| | set status to `Stopped`, and send chunk 0 (assuming 2 chunks) |
| Sends `Poll` | |
| | sends chunk 1 of previous status |
| last chunk received and status is `Stopped` so Exit popup | |

