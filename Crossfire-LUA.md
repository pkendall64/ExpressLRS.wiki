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
The script then sends _Poll_ commands which respond with subsequent chunks from the previously updated status record.

# Workflows

Commands start in the _Stopped_ (0) state.
There are 2 main workflows.

## Simple Workflow
1. LUA sends a _Start_ (1) command
2. The action is performed and the status is updated to _Running_ (2), this first chunk of the status is returned
3. LUA sends _Poll_ messages if there are more chunks required, and the next chunk is returned until all chunks returned
4. If the status returned in _Stopped_ (0) then finish.
5. After the timeout period (ms) in the response another go back to 3


## Confirmation Workflow

1. LUA sends a _Start_ (1) command
2. status is updated to _Confirmation_ (3), this first chunk of the status is returned
3. LUA sends _Poll_ messages if there are more chunks required, and the next chunk is returned until all chunks returned
4. User selects confirm on screen or cancels
5. LUA sends a _Confirmed_ (4) command
6. The action is performed and the status is updated to _Running_ (2), this first chunk of the status is returned
7. LUA sends _Poll_ messages if there are more chunks required, and the next chunk is returned until all chunks returned
8. If the status returned in _Stopped_ (0) then finish.
9. After the timeout period (ms) in the response another go back to 7
