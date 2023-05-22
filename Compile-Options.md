The following features can be enabled by either adding the relevant constants to the _csproj_ files
```xml
<DefineConstants>USE_Z;SMOOTHER_DENSITY</DefineConstants>
```
or by passing them on the command line
```cmd
dotnet build /p:DefineConstants="USE_Z%3BSMOOTHER_DENSITY"
```

## Options

* `USE_Z`:
adds a `Z` coordinate to the `Point` class, see [Point.cs](https://github.com/wo80/Triangle.NET/blob/master/src/Triangle/Geometry/Point.cs)

* `USE_ATTRIBS`:
adds an `Attributes` array to the `Vertex` class, see [Vertex.cs](https://github.com/wo80/Triangle.NET/blob/master/src/Triangle/Geometry/Vertex.cs)

* `SMOOTHER_DENSITY`:
adds a `Density` function to the `SimpleSmoother` class, see [SimpleSmoother.cs](https://github.com/wo80/Triangle.NET/blob/master/src/Triangle/Smoothing/SimpleSmoother.cs)