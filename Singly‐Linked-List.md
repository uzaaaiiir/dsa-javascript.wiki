# Linked List

# Linked List

<img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/1-linked-list.png" width="800" height="auto"/>

- **********************Linked List**********************
    - `head` — pointer to the first item in the list
    - `tail` — pointer to the last item in the list
    - `node` — item in the list
- Compared to arrays, linked list does not have to be stored contiguously within memory. Nodes are used to track the items in the list.

## Time Complexity

<img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/2-linked-list-time-complexities.png" width="600" height="auto"/>

- `push` — `O(1)`
    - Adds item to end of list
- `pop` — `O(n)`
    - Remove item from end of list
- `shift` — `O(1)`
    - Add item to beginning of list
- `unshift` — `O(1)`
    - Remove from beginning of list
- `insert` — `O(n)`
    - Add item add any index in the list
- `remove` — `O(n)`
    - Remove item at any index/value in the list

---

# `LinkedList` Constructor

## Steps

- Create new `Node`

    <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/3-linked-list-constructor-new-node.png" width="800" height="auto"/>
    
- Point `head` and `tail` to new `Node`
    
    <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/4-linked-list-constructor-head-tail.png" width="800" height="auto"/>    

## Code (`Node` & `LinkedList` Constructor)

```jsx
// Node 
class Node {
	value; 
	next;

	constructor(value) {
		this.value = value;
		this.next = next;
	}
}

class LinkedList {
	head = null;
	tail = null;
	length = 0;

	constructor(value) {
		if (!value) {
			this.head = new Node(value);
			this.tail = this.head
			this.length = 1;
		}
	}
}
```

---

# `push()`

- `push()` adds an item to the end of the list
- 2 cases for `push()`
    - Adding to an empty list
    - Adding to a list with one or more items

## Case 1: Empty List

- **Steps**
    - Create new `Node`
    - Point `head` and `tail` to new node

## Case 2: Non-Empty List

- **Steps**
    - Create new `Node`
        
        <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/5-linked-list-push-new-node.png" alt="New Node for push method" width="800" height="auto"/>
        
    - Point current `tail.next` to new `Node`
        
        <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/6-linked-list-push-tail-new-node.png" alt="Point tail.next to new node" width="800" height="auto"/>
        
    - Move `tail` to the new `Node`Code
        
        <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/7-linked-list-push-tail-new-node.png" alt="Move tail pointer to new node" width="800" height="auto"/>        

## `push()` Code

```jsx
push(value) {
	const node = new Node(value);

	if (this.head === null) {
		// If empty list
		this.head = node;
		this.tail = this.head;
	} else {
		// Point previous tail to new node
		this.tail.next = node;

		// Move tail to new node (end of list)
		this.tail = node;
	}

	this.length++;
	return this;
}
```

---