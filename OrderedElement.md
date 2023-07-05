
The `OrderedElement<T>` class encapsulates an element within an ordered collection and associates it with an ordering value. The order of an element can be explicitly set during its creation, allowing the containing list or set to arrange its elements based on these assigned order values. This could be particularly beneficial in situations where individual items of a collection carry inherent priority or sequence value, impacting the way they are processed or presented. The type of the encapsulated element is generic, making this a versatile solution for ordered collections containing diverse types of objects.

This class is primarily used by the [OrderedList<T>](https://github.com/kennethdevelops/CodersToolkitDocs/wiki/OrderedList) but you could use it on your own.

## Properties

### `order`

This public field represents the order value of the element in the list.

```csharp
public int order;
```

### `element`

This public field represents the encapsulated element in the list.

```csharp
public T element;
```

## Method

### `OrderedElement(order, element)`

This is the constructor for the `OrderedElement<T>` class. It creates a new instance of `OrderedElement<T>` with a specified order and element.

```csharp
public OrderedElement(int order, T element) {
    this.order   = order;
    this.element = element;
}
```

#### Parameters

- `order` (int): The order of the element.
- `element` (T): The encapsulated element.

## Use Cases

Suppose you are managing a task queue with tasks of varying priorities. Each task can be represented as an `OrderedElement<T>`, where `T` is the task object and `order` represents the priority. Tasks with higher priority would have a lower order value.

```csharp
OrderedElement<Task> highPriorityTask = new OrderedElement<Task>(1, task1);
OrderedElement<Task> lowPriorityTask = new OrderedElement<Task>(10, task2);
```

This way, the `OrderedList<T>` can manage these tasks efficiently according to their priorities.
