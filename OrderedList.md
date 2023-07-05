
The OrderedList<T> class represents a collection of elements, each associated with a priority or rank. This class allows for managing elements in a way that maintains their order based on assigned or inherent priorities. This could be particularly beneficial in scenarios where the order of processing or presentation of elements matters and is not necessarily determined by the order of insertion. The elements are arranged according to an order value, which can be explicitly set during addition or defaults to a pre-specified value. The order of elements can be manipulated as per the needs of the application, offering a flexible and efficient solution for managing ordered collections.

## Class Signature

```csharp
public class OrderedList<T> : IEnumerable<OrderedElement<T>>
```

## Constructors

### OrderedList()

Creates a new instance of the `OrderedList<T>` class.

```csharp
public OrderedList()
```

### OrderedList(int defaultOrder)

Creates a new instance of the `OrderedList<T>` class with a specified default order.

```csharp
public OrderedList(int defaultOrder)
```

**Parameters**

- `defaultOrder`: The default order for the elements.

## Properties

### Count

Returns the number of elements in the list.

```csharp
public int Count
```

## Methods

### Add(int order, T element)

Adds an element to the list with a specified order.

```csharp
public OrderedList<T> Add(int order, T element)
```

**Parameters**

- `order`: The order of the element.
- `element`: The element to add to the list.

**Returns**

Returns the updated list.

### Add(OrderedElement<T> element)

Adds an ordered element to the list.

```csharp
public OrderedList<T> Add(OrderedElement<T> element)
```

**Parameters**

- `element`: The ordered element to add to the list.

**Returns**

Returns the updated list.

### Remove(OrderedElement<T> element)

Removes an ordered element from the list.

```csharp
public OrderedList<T> Remove(OrderedElement<T> element)
```

**Parameters**

- `element`: The ordered element to remove from the list.

**Returns**

Returns the updated list.

### Remove(T element)

Removes an element from the list.

```csharp
public OrderedList<T> Remove(T element)
```

**Parameters**

- `element`: The element to remove from the list.

**Returns**

Returns the updated list.

### RemoveAt(int order)

Removes the element at a specific order from the list.

```csharp
public OrderedList<T> RemoveAt(int order)
```

**Parameters**

- `order`: The order of the element to remove.

**Returns**

Returns the updated list.

### RemoveAll(T element)

Removes all instances of a specific element from the list.

```csharp
public OrderedList<T> RemoveAll(T element)
```

**Parameters**

- `element`: The element to remove.

**Returns**

Returns the updated list.

### RemoveAll(Func<T, bool> condition)

Removes all elements that match the conditions defined by the specified predicate.

```csharp
public OrderedList<T> RemoveAll(Func<T, bool> condition)
```

**Parameters**

- `condition`: The predicate delegate that defines the conditions of the elements to remove.

**Returns**

Returns the updated list.

### GetOrderedElements()

Returns the list of ordered elements.

```csharp
public List<OrderedElement<T>> GetOrderedElements()
```

**Returns**

Returns the list of ordered elements.

### GetEnumerator()

Returns an enumerator that iterates through the list.

```csharp
public IEnumerator GetEnumerator()
```

**Returns**

An enumerator that can be used to iterate through the list.

## Operators

### operator - (OrderedList<T> list, OrderedElement<T> element)

Removes an ordered element from the list.

```csharp
public static OrderedList<T> operator - (OrderedList<T> list, OrderedElement<T> element)
```

**Parameters**

- `list`: The ordered list.
````markdown
- `element`: The ordered element to remove.

**Returns**

Returns the updated list.

### operator - (OrderedList<T> list, T element)

Removes an element from the list.

```csharp
public static OrderedList<T> operator - (OrderedList<T> list, T element)
```

**Parameters**

- `list`: The ordered list.
- `element`: The element to remove.

**Returns**

Returns the updated list.

### operator + (OrderedList<T> list, OrderedElement<T> element)

Adds an ordered element to the list.

```csharp
public static OrderedList<T> operator + (OrderedList<T> list, OrderedElement<T> element)
```

**Parameters**

- `list`: The ordered list.
- `element`: The ordered element to add.

**Returns**

Returns the updated list.

### operator + (OrderedList<T> list, T element)

Adds an element to the list.

```csharp
public static OrderedList<T> operator + (OrderedList<T> list, T element)
```

**Parameters**

- `list`: The ordered list.
- `element`: The element to add.

**Returns**

Returns the updated list.

## Examples

```csharp
OrderedList<int> priorityList = new OrderedList<int>();
priorityList = priorityList + 5;
priorityList = priorityList + 3;
priorityList = priorityList - 5;
```

The above example shows the instantiation of an ordered list of integers. The + operator is used to add elements 5 and 3, while the - operator removes element 5 from the list.

```csharp
OrderedList<string> toDoList = new OrderedList<string>(50);
toDoList.Add(1, "Wake up");
toDoList.Add(2, "Eat breakfast");
toDoList.Add(3, "Work");
toDoList.Remove("Work");
```

This example illustrates the usage of a `OrderedList` to manage a list of tasks in a to-do list. In this case, the tasks have been added in a certain order, and later, the task "Work" is removed from the list.
