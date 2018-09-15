* **Array** - fast index lookup, continuous data storage, needs sequential locations for storage
* **List**
  - ArrayList - Growing array with List interface
  - Vector ( Deprecated )  - Synchronized ArrayList, needs sequential locations for storage
  - Singly LinkedList - not good for indexing or quick search, best for memory efficient storage ( doesnt need sequential locations for storage )
  - Doubly LinkedList ( or LinkedList in java ) - two pointers allows forward and backward movement but costlier than singly linked list - implementation of the List and Deque interfaces
  - SkipList - Better for searching, as there will be pointers at certain distances, search can act like binary search
* **Set**
  - TreeSet - Sorted Set of items implemented with Red-Black balanced tree, good for searching, maintains the sorted order
  - HashSet - Maintains unique items using hashing technique
* **Map**
  - HashMap - hashes the keys and best for lookups, O(1) lookup time
  - HashTable(deprecated) - synchronized HashMap
  - LinkedHashMap - Can maintain insertion and access order, LruCache can be implemented, key's are hashed and provides faster lookup
  - TreeMap - entries are sorted based on their key
  - WeakHashMap - weak reference to the entries for the keys, allows efficient memory management by not holding strong reference
  - EnumMap - A specialized Map implementation for use with enum type keys. All of the keys in an enum map must come from a single enum type that is specified, explicitly or implicitly, when the map is created. Enum maps are represented internally as arrays. This representation is extremely compact and efficient.
  - IdentityMap - using reference-equality in place of object-equality when comparing keys (and values). In other words, in an IdentityHashMap, two keys k1 and k2 are considered equal if and only if (k1==k2). (In normal Map implementations (like HashMap) two keys k1 and k2 are considered equal if and only if (k1==null ? k2==null : k1.equals(k2)).)
* **Tree**
  - Binary Tree - each tree node has 0 - 2 children
  - Binary Search Tree - A Binary Tree where left node smaller than parent &  right node larger than or equals to parent.
  - Red and Black Tree - Balanced Binary Tree with Red-black mechanism
  - Avl Tree - Balanced Tree
  - Trie - Tree with nodes are chars, allows better dictionary lookup
  - Segment Tree
  - Splay Tree
  - B-Tree
* **Graph** - network of nodes
* **Queue**
  - ArrayDeque - both Queue and Stack backed by Array
  - LinkedList- Doubly linkedlist implementation with Queue interface
* **Stack**
  - ArrayDeque - both Queue and Stack backed by Array
  - Stack ( Deprecated )
* **Bag** - Unordered collection of items, allows add, remove, size, isEmpty and iteration
* **Heap** - Binary Search Tree represented in the form of array, can be minHeap or maxHeap, helps to keep track of min or max elements
  - PriorityQueue  - Java's heap implementation

# Thread safe data structures
* Vector ( Deprecated )
* Stack ( Deprecated )
* HashTable ( Deprecated )

## Blocking
* **Queue**
  - BlockingQueue
    - ArrayBlockingQueue
    - LinkedBlockingQueue
    - LinkedTransferQueue
    - PriorityBlockingQueue
    - SynchronousQueue

* **Deque** ( Stack + Queue )
  - BlockingDeque   
    - LinkedBlockingDeque

## Non-Blocking
* **Map**
  - ConcurrentMap
    - ConcurrentSkipListMap
    - ConcurrentHashMap

* **Deque** ( Stack + Queue )
  - ConcurrentLinkedDeque
  - ConcurrentLinkedQueue

* **List**
  - ConcurrentSkipListSet
  - CopyOnWriteArrayList
  - CopyOnWriteArraySet

* **Queue**
  - DelayQueue 

# Java Collections wrappers ( [Reference](https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html) )
( Map, List, Set, NavigableMap, NavigableSet, SortedMap, SortedSet etc)
* Unmodifyable 
* Synchronized
* Singleton
* Checked
* Empty





