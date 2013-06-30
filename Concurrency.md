A property of a program that describes how different pieces can be processed in parallel is called concurrency. There are a couple of popular ways that concurrency is implemented in languages and frameworks.

## Actors

Actor-based concurrency treats every element in the system as an actor. It was derived as part of research in the 1970's and is based upon some computational calculus. When an actor receives a message it can message other actors, create new actors, designate behavior for the next message received. These actions are all assumed to be sequence-less.

### Characteristics

* Each actor has it's own identity.
* There is no shared state.
* Each actor can create more actors.
* An actor can has a limited set of actors it can communicate with.
* Actor communication is called message passing.

The term "message passing" in Smalltalk was inspired by Alan Kay's work with Carl Hewitt in the 1970's. `[0]` Actors are the model of concurrency in Celluloid, Erlang, and Scala.

`[0]` - [ActorSystem - c2 wiki](http://c2.com/cgi/wiki?ActorSystem)

## Reactors

A reactor-based system is one in which there is a main looping thread that listens for events and dispatches those events to event handlers for processing. The event handler processes the event and then returns the response up the stack through a series of callbacks. Most reactor-based systems are single-threaded, but can be used in a multi-threaded context.

Examples of reactors include: Twisted (Python), node.js, EventMachine

### Criticisms

* Callback-based systems can be difficult to troubleshoot because the flow starts at the bottom of the stack, not at it's entry point.

### Fibers

A reaction to the increased complexity of "callback spaghetti" is the idea of Ruby fibers.

## Further Reading

* [Actor Model - wikipedia](https://en.wikipedia.org/wiki/Actor_model)
* [Celluloid](http://celluloid.io/)
* [Event Machine](https://github.com/eventmachine/eventmachine) also see [[EventMachine]]
* [Fibers & Cooperative Scheduling in Ruby igvita.com](http://www.igvita.com/2009/05/13/fibers-cooperative-scheduling-in-ruby/)
* [Reactor Pattern - wikipedia](http://en.wikipedia.org/wiki/Reactor_pattern)
* [Untangling Evented Code With Ruby Fibers - igvita.com](http://www.igvita.com/2010/03/22/untangling-evented-code-with-ruby-fibers/)