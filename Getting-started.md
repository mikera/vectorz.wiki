### Adding Vectorz as a dependency

You need to have the `Vectorz` library .jar and all its dependencies on your classpath if you want to use Vectorz. 

The easiest way to do this is to use [Maven](http://maven.apache.org/) (or a similar dependency manager like Leiningen) to download the latest [Vectorz release from the Clojars repository](https://clojars.org/net.mikera/vectorz).

If you want to download the dependencies manually, you can get them directly from the [Clojars repository](https://clojars.org/repo/net/mikera/vectorz/)

### Basic Vectorz types

`mikera.vectorz.Vector` is the most basic type in `Vectorz` - it represents a one-dimensional vector of double values, analogous to a normal Java array.

```java
import mikera.vectorz.*;
...
Vector v=Vector.of(1,2,3,4);
double sum=v.elementSum(); // => 10.0
```

### Factory classes

There are a lot of helpful static factory methods in the following classes:

 - mikera.vectorz.Vectorz
 - mikera.matrixx.Matrixx
 - mikera.arrayz.Arrayz

Example usage:

```java
Matrix m = Matrix.createSquareMatrix(10); // => 10x10 square matrix, initially filled with zeros
```