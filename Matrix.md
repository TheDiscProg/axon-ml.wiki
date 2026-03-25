# Matrix

Axon-ml provides a flexible Matrix as a basis for much of the linear algebra library and for machine learning.

## The Trait Matrix
The trait Matrix has the following signature: `Matrix[C[_], F[_], N]` where
* `C[_]` is the collection type, such as `Vector`
* `F[_]` is the computation context for the matrix
* `N` is the numberic type, i.e. Long, Double, BigDecimal

## Computational Context
Axon-ml provides two computational contexts:

```
  type Id[A] = A

  type Thunk[A] = () => A

  type Func[X, A] = X => A
```

The `Id` is eagerly computed whereas the `Thunk` type is lazily computed.
The `Func[X, A]` can be used to create a matrix of functions.