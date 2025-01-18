TreeMap Operations Practice Wiki
Overview
TreeMap in Java is a part of the java.util package and implements the NavigableMap interface. It provides methods to perform operations like sorting, searching, and accessing key-value pairs efficiently. It stores the elements in a sorted order based on the keys, and ensures that operations like insertion, deletion, and lookup are logarithmic in time complexity.

Key Operations on TreeMap
1. floorKey(K key)
Description: This method returns the largest key in the map that is less than or equal to the specified key.
Example: Finding the floor key for a given value in the TreeMap.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.floorKey(2));  // Output: 2
System.out.println(map.floorKey(4));  // Output: 3
2. ceilingKey(K key)
Description: This method returns the smallest key in the map that is greater than or equal to the specified key.
Example: Finding the ceiling key for a given value.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.ceilingKey(2));  // Output: 2
System.out.println(map.ceilingKey(4));  // Output: null
3. subMap(K fromKey, boolean fromInclusive, K toKey, boolean toInclusive)
Description: Returns a view of the portion of the map whose keys are between the specified fromKey and toKey.
Example: Extracting a range of key-value pairs from the map.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");
map.put(4, "Four");

System.out.println(map.subMap(2, true, 4, false));  // Output: {2=Two, 3=Three}
4. headMap(K toKey, boolean toInclusive)
Description: Returns a view of the portion of the map with keys strictly less than the specified toKey.
Example: Fetching all elements before a given key.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.headMap(3, true));  // Output: {1=One, 2=Two}
5. tailMap(K fromKey, boolean fromInclusive)
Description: Returns a view of the portion of the map with keys greater than or equal to the specified fromKey.
Example: Fetching all elements from a given key onwards.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.tailMap(2, true));  // Output: {2=Two, 3=Three}
6. firstEntry()
Description: Returns the first entry in the map (the entry with the smallest key).
Example: Retrieving the entry with the smallest key.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.firstEntry());  // Output: 1=One
7. lastEntry()
Description: Returns the last entry in the map (the entry with the largest key).
Example: Retrieving the entry with the largest key.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.lastEntry());  // Output: 3=Three
8. higherKey(K key)
Description: Returns the smallest key strictly greater than the specified key.
Example: Finding the next higher key.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.higherKey(2));  // Output: 3
9. lowerKey(K key)
Description: Returns the largest key strictly smaller than the specified key.
Example: Finding the next lower key.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.lowerKey(2));  // Output: 1
10. remove(Object key)
Description: Removes the entry for the specified key if it is present in the map.
Example: Deleting a key-value pair from the map.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

map.remove(2);
System.out.println(map);  // Output: {1=One, 3=Three}
11. pollFirstEntry()
Description: Removes and returns the first (lowest) entry in the map.
Example: Deleting and returning the entry with the smallest key.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.pollFirstEntry());  // Output: 1=One
12. pollLastEntry()
Description: Removes and returns the last (largest) entry in the map.
Example: Deleting and returning the entry with the largest key.
java
Copy
TreeMap<Integer, String> map = new TreeMap<>();
map.put(1, "One");
map.put(2, "Two");
map.put(3, "Three");

System.out.println(map.pollLastEntry());  // Output: 3=Three
Practical Example: Store Items by Price
Consider a scenario where we have an e-commerce store, and we need to store items with their prices and perform various operations to retrieve the items in different price ranges.

Problem Setup
We have a TreeMap<Integer, Set<Item>> itemsByPrice where:

The key is the price.
The value is a Set<Item> (since multiple items can have the same price).
The Item class has:

An id for identification.
A price for the price of the item.
Sample Code:
java
Copy
import java.util.*;

class Item {
    int id;
    int price;

    Item(int id, int price) {
        this.id = id;
        this.price = price;
    }

    @Override
    public String toString() {
        return "Item{id=" + id + ", price=" + price + "}";
    }
}

public class Store {
    private final TreeMap<Integer, Set<Item>> itemsByPrice = new TreeMap<>();
    private final Map<Integer, Item> itemsById = new HashMap<>();

    public void addItem(int id, int price) {
        Item item = itemsById.get(id);
        if (item != null) {
            removeItem(id);
        } else {
            item = new Item(id, price);
        }
        itemsByPrice.computeIfAbsent(price, k -> new HashSet<>()).add(item);
        itemsById.put(id, item);
    }

    public Item removeItem(int id) {
        Item item = itemsById.remove(id);
        if (item != null) {
            itemsByPrice.get(item.price).remove(item);
            if (itemsByPrice.get(item.price).isEmpty()) {
                itemsByPrice.remove(item.price);
            }
        }
        return item;
    }

    public Set<Item> getItemsInPriceRange(int start, int end) {
        return new HashSet<>(itemsByPrice.subMap(start, true, end, true).values().stream().flatMap(Set::stream).toList());
    }

    public Set<Item> getMostExpensiveItem() {
        return itemsByPrice.lastEntry().getValue();
    }

    public Set<Item> getLeastExpensiveItem() {
        return itemsByPrice.firstEntry().getValue();
    }

    // Other methods omitted for brevity...
}
Conclusion
This wiki provided a set of practical examples and use cases for common TreeMap operations in Java. These operations are extremely useful when you need to maintain a sorted map of keys and perform efficient queries, especially when dealing with ranges or needing to find elements greater or smaller than a given key. By practicing these operations, you can efficiently handle data in sorted structures while ensuring optimal time complexity for your operations.