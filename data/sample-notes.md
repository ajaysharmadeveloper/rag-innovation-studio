# Lecture notes: Data Structures (CS201)

## Unit 1: Arrays and linked lists

- An array stores elements in contiguous memory; access by index is O(1).
- Inserting in the middle of an array is O(n) because elements must shift.
- A linked list stores nodes that point to the next node; insertion after a known node is O(1).

## Unit 2: Stacks and queues

- A stack is Last-In-First-Out (LIFO). Operations: push, pop, peek.
- A queue is First-In-First-Out (FIFO). Operations: enqueue, dequeue.
- Use a stack for undo, bracket matching and depth-first search.
- Use a queue for scheduling and breadth-first search.

## Unit 3: Trees

- A binary search tree keeps smaller keys on the left and larger keys on the right.
- Search, insert and delete are O(log n) on a balanced tree and O(n) in the worst case.

## Exam tips

- Unit 2 carries 20 marks in the mid-term test.
- Practise writing stack and queue code by hand; it is asked every year.
