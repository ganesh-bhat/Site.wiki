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
    - ArrayBlockingQueue - This is a classic "bounded buffer", in which a fixed-sized array holds elements inserted by producers and extracted by consumers. Once created, the capacity cannot be changed. Attempts to put an element into a full queue will result in the operation blocking; attempts to take an element from an empty queue will similarly block.
    - LinkedBlockingQueue - optionally-bounded blocking queue based on linked nodes. This queue orders elements FIFO (first-in-first-out). The head of the queue is that element that has been on the queue the longest time. The tail of the queue is that element that has been on the queue the shortest time.Linked queues typically have higher throughput than array-based queues but less predictable performance in most concurrent applications.
    - LinkedTransferQueue
    - PriorityBlockingQueue
    - SynchronousQueue - A blocking queue in which each insert operation must wait for a corresponding remove operation by another thread, and vice versa. Synchronous queues are similar to rendezvous channels used in CSP and Ada. They are well suited for handoff designs, in which an object running in one thread must sync up with an object running in another thread in order to hand it some information, event, or task.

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

## Additional google collections ( [Guava here](https://google.github.io/guava/releases/snapshot-jre/api/docs/) )



