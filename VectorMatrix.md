# VectorMatrix
Axon-ml uses Scala's immutable Vector as the default collection type.

To make life easier, `VectorMatrix` provides three methods to create matrices from Vectors:

```
  def fromDoubleVector(data: Vector[Vector[Double]]): Matrix[Vector, Id, Double]

  def fromBigDecimalVector(data: Vector[Vector[BigDecimal]]): Matrix[Vector, Id, BigDecimal] 

  def liftThunk[N](data: Vector[Vector[N]])(implicit N: Numeric[N]): Matrix[Vector, Thunk, N]

  def fromFunctionVectors[X, A](functions: Vector[Vector[X => A]])(implicit
      F: Functor[({ type F[T] = X => T })#F],
      N: Numeric[A]
  ): VectorMatrix[({ type F[T] = X => T })#F, A]
```

These methods allow to create instances of a Matrix using Vectors and Id or Thunk as well as a matrices of functions.

## Working with Lazy thunks
The method `liftThunk` creates a lazy matrix. There results are not evaluated until you make a specific call. To evaluate the results, you can use the `baseData` of a matrix and pass this to the `ThunkDSL`'s method: 

`def execute[N](thunks: Vector[Vector[Thunk[N]]]): Vector[Vector[N]]`.

## Working with matrices of functions
Here is a basic example of how to create matrices of functions:
```
    val f1 = (x: Double) => x + 1
    val f2 = (x: Double) => x * 2
    val f3 = (x: Double) => x - 3
    val f4 = (x: Double) => x * x

    val functions: Vector[Vector[Double => Double]] = Vector(
      Vector(f1, f2),
      Vector(f3, f4)
    )
    val matrix = VectorMatrix.fromFunctionVectors(functions)
```

Then, to use it:
```
      val scaled = matrix.scale(2.0)
      val input = 5.0

      val result =
        (0 until (scaled.rows.toInt)).map { r =>
          (0 until (scaled.columns.toInt)).map { c =>
            scaled.get(r + 1, c + 1)(input)
          }.toVector
        }.toVector

      assert(result == Vector(Vector(12.0, 20.0), Vector(4.0, 50.0)))

```
So, the `input` is applied to each of the functions, and then it is scaled.

Currently, the support of matrices of functions is limited, but we should look at developing it.