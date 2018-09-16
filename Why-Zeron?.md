Zeron certainly wasn't created because there weren't enough frameworks. In fact it started because there were too many. Zeron (originally Zero) was a zero-library framework for writing modern javascript applications. It was a guide to building _from scratch_ applications, primarily with out of the box _design patterns_, and a number of _how-to guides_ on building some mission-critical functions. 

Fast-forward a bit and Zeron was born. Still a super-light framework using mostly out of the box design patterns, but supported by a minimal library, easy install, and a slightly different purpose. Zeron is a functional application framework, encouraging functional (and reactive) programming over an object-oriented approach. The core reason for this is to keep *State related errors* to an absolute minimum. State is stored in one place, and has simple mechanisms to change and track.

Zeron is also a zero-dependency framework, making it less prone to errors caused by other programs - however it plays nicely with any other lower-level library (Rxjs, Ramda, jQuery) and bundlers (parcel, webpack, etc).

Zeron's core functionality lies in:
- Dynamic Components - (The view)
- Push-state Routing - (The router)
- Data flow - (The data)

While *Dynamic Components* and *Push-state Routing* are targeted at the front-end, *Data-flow* can be used in both front and backend projects.