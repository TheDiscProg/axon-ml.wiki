# VectorMatrix
Axon-ml uses Scala's immutable Vector as the default collection type.

To make life easier, `VectorMatrix` provides three methods to create matrices from Vectors:

```
  def fromDoubleVector(data: Vector[Vector[Double]]): Matrix[Vector, Id, Double]

  def fromBigDecimalVector(data: Vector[Vector[BigDecimal]]): Matrix[Vector, Id, BigDecimal] 

  def liftThunk[N](data: Vector[Vector[N]])(implicit N: Numeric[N]): Matrix[Vector, Thunk, N]
```

These methods allow to create instances of a Matrix.

## Working with Lazy thunks
The method `liftThunk` creates a lazy matrix. There results are not evaluated until you make a specific call. To evaluate the results, you can use the `baseData` of a matrix and pass this to the `ThunkDSL`'s method: 

`def execute[N](thunks: Vector[Vector[Thunk[N]]]): Vector[Vector[N]]`.