# Quick overview

Echo is a generic framework for pathfinding algorithms written in C#. It relies on System.Numerics.Vectors library to do vector algebra. Current status: **in development**.

Sometimes you don't need the optimal path from point A to point B, but rather a path with given length, number of turns or intersections, a path containing certain points and so on. For these needs Echo framework provides `Tracer` class, which has several extension points you can use to control the way its `Search` method works.

In times when you actually need the shortest path from point A to point B, `Tracer` class got you covered with its `SearchForShortestPath` method.

# Generic algorithm description

Before we dive in jolly configuration, i'd like to describe how `Tracer` is searching for paths. 

When `Tracer.Search` method is called, a number of `Wave` objects are created - one for each direction returned from `IWaveSpawningStrategy.Execute` method. After that, supplied `IWaveQueue` is populated with new objects and cycle begins. On every iteration a `Wave` object is dequeued and processed as follows: first, `IMap.Move` method is called to retrieve next location of the wave given its current location and direction. If returned value is `null` the wave is considered to be stopped and the cycle continues without the wave being added to the processing queue. In other cases, new location is added to `Wave.PathSegment` property and the wave is checked to be acceptable. If `IWaveFilter.Is` method of corresponding filter returns `true` the wave is considered to be consumed - its full path is reconstructed and `yield return`'ed from the `Tracer.Search` method in form of `IReadOnlyList<Vector3>`. If acceptance check failed, fade check is executed according to supplied `IWaveFilter`. If fade condition is satisied, cycle continues without adding the wave to the processing queue. Otherwise, new waves are created - one for each direction retrieved with `IWaveSpreadingStrategy.Execute` method. Then, the wave and its 'children' are added to the processing queue and cycle repeats.

# Generic algorithm configuration

`Tracer` class implements the algorithm described above, but it can't produce any results on its own - it requires concrete implementations of mentioned interfaces to define how to move, filter, create and queue `Wave` objects. So let's take a quick look at these interfaces and their basic implementations i provide:

1. `IWaveSpawningStrategy` - provides directions that are used to create initial waves. Simple as it is, it **absolutely has to be supplied**. 

    Shipped implementations: `Echo.SpawningStrategies.Spawn4x2D`, `Echo.SpawningStrategies.Spawn8x2D`, `Echo.SpawningStrategies.SpawnSingle`.

2. `IWaveQueue` - processing queue serves 2 purposes: stores currently active waves and defines order in which they are processed. 

    Shipped implementations: `Echo.QueueAdapters.StackAdapter` (adapter for `System.Collections.Generic.Stack<T>` class, promotes depth-first search), `Echo.QueueAdapters.QueueAdapter` (adapter for `System.Collections.Generic.Queue<T>` class, promotes breadth-first search), `Echo.QueueAdapters.QueueOrderedByDistance` (dictionary wrapper used specifically in shortest path search). If not supplied, `Echo.QueueAdapters.QueueAdapter` is used by default.

3. `IMap` - used to retrieve next position for a wave, **absolutely has to be supplied**. 

   Shipped implementation: `Echo.Maps.GridMap` (represents cellular field 2D or 3D).

4. `IWaveFilter` - tracer consumes two filters: one is used to filter acceptable waves, another - to filter waves that should be removed from the processing queue. Obviously, first one **absolutely has to be supplied**. Second one can be left unset, but be wary of waves multiplying and going in circles. 
    
    Shipped implementations: `Echo.Filters.AreaFilter` (filters waves within specified rectangular area), `Echo.Filters.GlobalIntersectionsFilter` (filters waves that intersect with other waves' paths), `Echo.Filters.IntersectionsFilter_M` (filters waves that has intersections within their paths, low memory consumption), `Echo.Filters.IntersectionsFilter_P` (same as previous, but works faster in expence of memory usage), `Echo.Filters.Stuckfilter` (filters waves with two or more successive equal waypoints within their paths). 
    
    There are also support filters defined in `Echo.Filters.Support` namespace that can be used to combine concrete ones or employ predicate expressions.

5. `IWaveSpreadingStrategy` - provides directions that are used to create additional waves from given. Technically not necessarily required, but initially created waves won't get you far on their own, so it is still **absolutely has to be supplied**. 

   Shipped implementations: `Echo.SpreadingStrategies.Spread2x2D` (produces 2 vectors orthogonal to direction vector of given wave), `Echo.SpreadingStrategies.Spread4x2D` (produces 2 vectors orthogonal to direction vector of given wave and 2 vectors equal to sums of respective vectors and the direction vector).