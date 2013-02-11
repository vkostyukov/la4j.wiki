All ***la4j*** entities (including matrices, vectors, factories, linear systems and etc) can be serializated and deserializated dirrectly through ```java.io.ObjectOutputStream``` and ```java.io.ObjectInputStream``` classes.

Serialization:
```java
Matrix a = new Basic2DMatrix(...);
OutputStream out = new ObjectOutputStream(FileOutputStream("matrix.bin"));
out.writeObject(a);
out.close();
```

Deserialization:
```java 
InputStream in = new ObjectInputStream(FileInputStream("matrix.bin"));
Matrix a = (Matrix) in.readObject();
in.close();
```