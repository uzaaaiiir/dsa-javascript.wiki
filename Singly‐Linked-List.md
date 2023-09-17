# Linked List
* [Linked List Full Code](https://github.com/uzaaaiiir/dsa-javascript/blob/main/linked-list.js)

# Linked List

<img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/1-linked-list.png" width="800" height="auto"/>

-   **Linked List**
    -   `head` — pointer to the first item in the list
    -   `tail` — pointer to the last item in the list
    -   `node` — item in the list
-   Compared to arrays, linked list does not have to be stored contiguously within memory. Nodes are used to track the items in the list.

## Time Complexity

<img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/2-linked-list-time-complexities.png" width="600" height="auto"/>

-   `push` — `O(1)`
    -   Adds item to end of list
-   `pop` — `O(n)`
    -   Remove item from end of list
-   `shift` — `O(1)`
    -   Add item to beginning of list
-   `unshift` — `O(1)`
    -   Remove from beginning of list
-   `insert` — `O(n)`
    -   Add item add any index in the list
-   `remove` — `O(n)`
    -   Remove item at any index/value in the list

---

# `LinkedList` Constructor

## Steps

-   Create new `Node`

      <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/3-linked-list-constructor-new-node.png" width="800" height="auto"/>

-   Point `head` and `tail` to new `Node`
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
            this.tail = this.head;
            this.length = 1;
        }
    }
}
```

---

# `push()`

-   `push()` adds an item to the end of the list
-   2 cases for `push()`
    -   Adding to an empty list
    -   Adding to a list with one or more items

## Case 1: Empty List

-   **Steps**
    -   Create new `Node`
    -   Point `head` and `tail` to new node

## Case 2: Non-Empty List

-   **Steps**

    -   Create new `Node`
        <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/5-linked-list-push-new-node.png" alt="New Node for push method" width="800" height="auto"/>

    -   Point current `tail.next` to new `Node`
        <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/6-linked-list-push-tail-new-node.png" alt="Point tail.next to new node" width="800" height="auto"/>

    -   Move `tail` to the new `Node`Code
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

# `pop()`

-   `pop()` removes an item from the end of the array.
-   3 cases:
    -   Empty list
    -   List with more than one item
    -   List with one item

## Case 1: Empty List

-   Steps:
    -   Check if `head` is null

## Case 2: List with more than one item

-   **Steps**

    -   Have a `temp` pointer and a `pre` pointer before the `temp` node
        <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/8-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>

    -   Iterate until `temp.next` is null.

        -   If `temp.next` is not `null`, we move `pre` to point to the same `temp` node.
        -   Once `temp.next` is `null`, we move the `tail` pointer to point to `pre`.
            <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/9-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>
            <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/10-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>
            <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/11-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>
            <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/12-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>
            <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/13-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>

    -   Set `tail` on `pre`
        <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/14-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>

    -   Set `tail.next` to `null`

        -   `temp` is used to return the node
            <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/15-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>

## Case 3: List with one item

-   **Steps:**
    -   Set `head` and `tail` to `null`
        <img src="https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/2-linked-list/16-linked-list-pop.png" alt="Move tail pointer to new node" width="800" height="auto"/>

## `pop()` code

```jsx
pop() {
	// Empty list
	if (!this.head) return undefined;

	// Temps to iterate through list
	let temp = this.head;
	let pre = this.head;

	// While next exists, continue through
	while (temp.next) {
		pre = temp;
		temp = temp.next;
	}

	// Set tail to second last node
	this.tail = pre;
	this.tail.next = null;
	this.length--;

	if (this.length === 0) {
		this.head = null;
		this.tail = null;
	}

	return temp;
}
```
