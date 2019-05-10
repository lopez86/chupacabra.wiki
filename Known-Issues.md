### Main GRPC Server

* Password hashing and session ID creation are not strong enough, should move to a more robust solution

### Tic Tac Toe Game

* Game history and game results are not saved anywhere
* Logic around timeouts is not great right now - need better logic around identifying timeouts and figuring out what to do. It will likely be best to have no winner if at least one player has not made any moves (maybe don't even really log this?)
* Since we're using python we may want a separate server to continually loop through Redis keys and check if games have expired. This will ensure that if players just stop playing that a result can still be logged. We don't want to be dependent on waiting for user requests for things like this