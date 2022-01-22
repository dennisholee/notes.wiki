
Reliability - Design for something that goes wrong
Security - Design for adversary trying to make things go wrong

Redundancy - Increases reliability but also increases the attack surface



# Strategies

## Load Balancing

## Load Shedding
* Maximum connections concept too imprecise
* Under heavy load, thread contention, context switching, garbage collection, and I/O contention
* The goal of load shedding is to keep latency low for the requests that the server decides to accept so that the service replies before the client times out

https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/