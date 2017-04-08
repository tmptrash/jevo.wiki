> This document describes network protocol between jevo (server) and visualizer (client) applications. It helps developers write their own visualizer...

First, i have to mention that it's based on simple [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) protocol and uses [Julia streams](https://docs.julialang.org/en/stable/manual/networking-and-streams/) inside. Take a look on [this simple example](https://docs.julialang.org/en/stable/manual/networking-and-streams/#a-simple-tcp-example) of client/server for details. Second thought is that this protocol is similar to WebSockets, because of two directional (server -> client, client -> server) requests. [Here](https://github.com/tmptrash/jevo/tree/master/src/net) you can find implementation of [server](https://github.com/tmptrash/jevo/blob/master/src/net/Server.jl) and [client](https://github.com/tmptrash/jevo/blob/master/src/net/Client.jl), which do main job.

Let's take a look on server. It should be created first, before any client try to connect. For this `Server.create()` method should be used. Let's try this in a julia console ran from jevo folder:
```julia
include("src\\global\\ImportFolders.jl")
using Server
server = Server.create(ip"127.0.0.1", 3030)
```
Here is an output of this command:
```
INFO: Slow Server created on 127.0.0.1:3030
Server.ServerConnection(Task[],TCPSocket[],...)
```
Server works in asynchronous way. It means, that you have to have some external loop, which calls [yield()](https://docs.julialang.org/en/stable/stdlib/parallel/?highlight=yield#Base.yield) or [yieldto()](https://docs.julialang.org/en/stable/stdlib/parallel/?highlight=yield#Base.yieldto) functions to supress server check new requests answer on existing and so on.