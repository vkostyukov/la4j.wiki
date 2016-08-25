# Input
todo

# Output
Simply use the `toCsv()` or `toMatrixMarket()` methods on the matrix to produce a `String` that can be written to a file. For example,

```java
Files.write(Paths.get("some_matrix.mtx"), matrix.toMatrixMarket().getBytes());
```