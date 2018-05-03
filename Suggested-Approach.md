# Suggested First Steps

## Explore the Domain
We suggest you play around a bit with the domain code.

* Add extra boids of different species.
* Make the simulation run faster/slower.
* Change a boid's maximum speed to 0.


## Species Colors
Next, it may be interesting to assign different colors to the two species.
You will probably need to define a `ValueConverter` and find a way
to distinguish a boid's species. For now, you can hard code red and green
for hunters and preys respectively (or any other color), but you will
have to clean that up later on.


## Introducing View Models
The View now needs a boid's position and species. Currently, it grabs
this information straight from the domain objects.
Define `BoidViewModel` that will act as an intermediary between Model and View.
Wrap each `Boid` object in a `BoidViewModel` object and expose these
to the view.

In the given code, the `MainWindow` acts as its own DataContext.
This needs fixing: create a `WorldViewModel` that wraps
a `World` and exposes the population of boids. Use an instance
of this class as the `DataContext` and update all bindings
so that all boids appear.
