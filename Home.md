# Quick overview

Echo is a generic framework for pathfinding algorithms written in C#. It relies on System.Numerics.Vectors library to do vector algebra.

Sometimes you don't need the optimal path from point A to point B, but rather a path with given length, number of turns or intersections, a path containing certain points and so on. For these needs Echo framework provides `Tracer` class, which has several extension points you can use to control the way its `Search` method works.

Sometimes you actually need the shortest path from point A to point B. And again, `Tracer` class got you covered with its `SearchForShortestPath` method.

# Generic algorithm description

Before we dive in jolly configuration, i'd like to describe how `Tracer` is searching for paths. 

When `Tracer.Search` method is called, a number of `Wave` objects are created - one for each direction returned from `IWaveSpawningStrategy.Execute` method. After that, supplied 'IWaveQueue' implementation is populated with new objects and cycle begins. On every iteration a `Wave` object is dequeued and processed as follows: first, `IMap.Move` method is called to retrieve next location of the wave given its current location and direction. If returned value is `null` the wave is considered to be stopped and the cycle continues without the wave being added to the processing queue. In other cases, new location is added to `Wave.PathSegment` property and the wave is checked to be acceptable. If `IWaveFilter.Is` method of corresponding filter returns `true` the wave is considered to be consumed - its full path is reconstructed and `yield return`'ed from the `Tracer.Search` method in form of `IReadOnlyList<Vector3>`. If acceptance check failed, fade check is executed according to supplied `IWaveFilter`. If fade condition is satisied, cycle continues without adding the wave to the processing queue. Otherwise, new waves are created - one for each direction retrieved with `IWaveSpreadingStrategy.Execute` method. Then, the wave and its 'children' are added to the processing queue and cycle repeats.

# Configuration

