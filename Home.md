### Definitions:

* Traversable object implements following contract:

    ```java
    void forEach(Consumer<? super T> consumer);
    ```
* argument Consumer is standard callback for element of a Traversable
* note that Traversable is inspired by Java 8 java.lang.Iterable
* Stream object is a Traversable and furthermore implements following contract:

    ```java
    Stream<T> filter(Predicate<? super T> predicate);
    <R> Stream<R> map(Function<? super T, ? extends R> mapper);
    <R> Stream<R> flatMap(Function<? super T, ? extends Traversable<? extends R>> mapper);
    <R> Stream<R> accumulate(Accumulator<? super T, ? extends R> accumulator);
    ```
* Predicate, Function and Accumulator are inspired by Java 8 functional interfaces
* AbstractStream is a default implementation of Stream contract
* each AbstractStream must implement Traversable interface
* sequence of stream operations:
    * AbstractStream is defined by itself and parent AbstractStream
    * leaf-to-root sequence of AbstractStreams is defined by AbstractStream parenthood
    * root AbstractStream has reference to base Traversable which is meant to hold the actual data to be traversed

### AbstractStream key properties:

* immutability: AbstractStream is immutable
* reusability: AbstractStream is reusable to the extent of its base Traversable reusability
* null safe: execution fails early in AbstractStream when null occurs where it shouldn't