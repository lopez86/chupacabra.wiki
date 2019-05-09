## Architecture Basics

This project uses a microservices architecture. Self-contained pieces are deployed as different services that can communicate between one another to run commands. There are a number of advantages of this setup. With many separate services, scaling can be done by simply firing up more servers. While I have not attempted to build a complete scalable system, other services such as load balancers can be used to manage a cluster of servers.

Additionally, by using microservices with fairly generic interfaces (besides protobufs, for example, building fairly abstracted clients for specific tasks such as user authentication and user session handling), it can be easy to swap out one piece of the architecture for another. For example, if a Python-based service becomes a performance bottleneck, it can be rewritten in C++ to get improvements from things like proper multithreading and generally faster operation. Or, if a major problem is found with using Redis as a key-value store, a different system could be swapped in without too much effort.

Currently, internal communication between custom-built servers (i.e. not including databases) is handled via protocol buffers (protobufs) and GRPC-based servers. This allows for data to be sent in compressed formats.

## Client Server Communication

![Client/Server Architecture](https://github.com/lopez86/chupacabra/blob/master/docs/images/GameClientToServer.png)

While GRPC endpoints for the users to interact with the service are provided, GRPC is not necessarily always a good option for client-server communication. It requires the client to have a tech stack involving protobufs and GRPC.

To make it easier for clients to be built without requiring adding to the client-side tech stack, a Flask server is also provided. This server simply converts json blobs from HTTP POST requests into GRPC messages and passes them into the GRPC server. It might be more ideal for a single server to handle both GRPC and Flask endpoints, but this architecture is easier to build.

## Main Server Architecture

![Main Server Architecture](https://github.com/lopez86/chupacabra/blob/master/docs/images/MainServer.png)

At present, all requests are sent to the main "Chupacabra" server (again, in an enterprise environment, you'll want to flesh this out a bit more with things like load balancing and likely geographic region-based servers for better performance).

This server has several purposes. It
1. Performs user authentication and other basic user-platform interactions.
1. Holds a record of persistent user sessions so that logins only have to be done once in a while
1. Passes game-specific requests to the relevant game servers.

The Chupacabra server does not directly hold very much state. A postgres database is used for persistent storage of user information. For things like user sessions, which last for a limited time, Redis is used as a fast lookup with TTL and LRU cache functionality. It may also be useful to save a limited persistent record of user logins and user sessions to help out with data analytics, but that is not currently done. Additionally, if a very large number of users are interacting with the system, caching some information on regular users for faster logins might be worth doing.

As implied above, games are run by separate services. The Chupacabra server simply needs to be told what is available and where on deploy. Games are completely left to their own devices on design architecture except for requiring the relevant GRPC endpoints for the server to interact with them.

## Game Server Architecture

![An Example Game Server Architecture](https://github.com/lopez86/chupacabra/blob/master/docs/images/GameServer.png)

Right now, an implementation of a single game, Tic Tac Toe, is provided. The server does not hold any game state in memory (this would be bad if we're load balancing many servers since a user would have to always be hitting the same server while a game is running). Instead, the server knows how to retrieve game data from a common source and perform actions.

Game state and also game requests are held in Redis databases. Because Tic Tac Toe is such a simple game, there is not that much information to save, so serializing, deserializing and passing data back and forth to Redis is not going to be a problem.

In a more complete system, we would also want to have databases to save things such as the game result when it ends and potentially even things like the move history of a game, but this is not done yet. The move history of games would potentially provide training data for bots, allow people to analyze game strategies, allow us to replay the game, and more. Game history might be best done in a system such as Elasticsearch for many games since for more complex games moves may not all fit neatly into a relational model.

## Other things not done right now

As I've mentioned, there are some features that an enterprise system would need that are not currently done. Proper authentication (including secure connections) and load balancing would certainly be advisable. Proper logging would be very useful as well for system monitoring and maintenance.

There are other endpoints that need to be added and/or implemented. Things like requesting a password change, two-factor authentication would help out with system security. Access to general user logs (like win/loss records, user rankings, etc) would also be valuable to users.

Currently, clients are also not provided (besides the basic GRPC stubs and Flask endpoints). These could be implemented in several different languages. A frontend is also not provided. This will be very game-dependent, so a common frontend is likely not going to work.