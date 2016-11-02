# All the types of acceptor

- Fixed number of servers all listening.
- Server pings supervisor when it gets a connection.
- Fixed number of acceptors, pass ownership on connection.
- Ace pattern with governors.

# The lessons from this project.

TCP closing from client side.

patterns of pool architecture.

init needs to finish for supervisor to start next process. send to self and handle init call back.

Not using a supervisor even when supervising processes. codesmell for this is a one_for_all refresh mechanism.

### 0.6.0
No need for internal supervision tree

ports are processes,

genservers need to trap exits.

exit signal is not a message until it is transformed.

dialyzer doesn't work on .exs files and takes ALOT of memory

Do as a chess talk. where does host information come from in sinatra?