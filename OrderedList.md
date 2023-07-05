The `OrderedList<T>` class represents an ordered list of elements of a specified type. It's especially useful in cases where elements need to be processed or handled in a specific order, such as managing callbacks in an Event Manager where some methods need to execute earlier than others.

## Class Signature

```csharp
public class OrderedList<T> : IEnumerable<OrderedElement<T>>
```

## Constructors

### public `OrderedList()`

Creates a new instance of the `OrderedList<T>` class.

### public `OrderedList(int defaultOrder)`

Creates a new instance of the `OrderedList<T>` class with a specified default order.

**Parameters**

- `defaultOrder`: The default order for the elements.

## Properties

### public int `Count`

Returns the number of elements in the list.

## Methods

### public OrderedList<T> `Add(int order, T element)`

Adds an element to the list with a specified order.

**Parameters**

- `order`: The order of the element.
- `element`: The element to add to the list.

**Returns**

Returns the updated list.

### public OrderedList<T> `Add(OrderedElement<T> element)`

Adds an ordered element to the list.

**Parameters**

- `element`: The ordered element to add to the list.

**Returns**

Returns the updated list.

### public OrderedList<T> `Remove(OrderedElement<T> element)`

Removes an ordered element from the list.

**Parameters**

- `element`: The ordered element to remove from the list.

**Returns**

Returns the updated list.

### public OrderedList<T> `Remove(T element)`

Removes an element from the list.

**Parameters**

- `element`: The element to remove from the list.

**Returns**

Returns the updated list.

### public OrderedList<T> `RemoveAt(int order)`

Removes the element at a specific order from the list.

**Parameters**

- `order`: The order of the element to remove.

**Returns**

Returns the updated list.

### public OrderedList<T> `RemoveAll(T element)`

Removes all instances of a specific element from the list.

**Parameters**

- `element`: The element to remove.

**Returns**

Returns the updated list.

### public OrderedList<T> `RemoveAll(Func<T, bool> condition)`

Removes all elements that match the conditions defined by the specified predicate.

**Parameters**

- `condition`: The predicate delegate that defines the conditions of the elements to remove.

**Returns**

Returns the updated list.

### public List<OrderedElement<T>> `GetOrderedElements()`

Returns the list of ordered elements.

**Returns**

Returns the list of ordered elements.

### public IEnumerator `GetEnumerator()`

Returns an enumerator that iterates through the list.

**Returns**

An enumerator that can be used to iterate through the list.

## Operators

### public static OrderedList<T> `operator - (OrderedList<T> list, OrderedElement<T> element)`

Removes an ordered element from the list.

**Parameters**

- `list`: The ordered list.
- `element`: The ordered element to remove from the list.

**Returns**

Returns the updated list.

### public static OrderedList<T> `operator - (OrderedList<T> list, T element)`

Removes an element from the list.

**Parameters**

- `list`: The ordered list.
- `element`: The element to remove from the list.

**Returns**

Returns the updated list.

### public static OrderedList<T> `operator + (OrderedList<T> list, OrderedElement<T> element)`

Adds an ordered element to the list.

**````markdown
Parameters**

- `list`: The ordered list.
- `element`: The ordered element to add.

**Returns**

Returns the updated list.
