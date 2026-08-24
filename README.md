# MIT-6.006-Introduction-to-Algorithms-
MIT Open Course Ware 6.006 – Personal study notes, Python implementations, and algorithmic thinking for AI research.

Lecture 1 – Peak Finding (Part 1)
Introduction

Today I started MIT 6.006 – Introduction to Algorithms.

The first problem introduced in the course is Peak Finding. Although it looks simple, it teaches an important lesson: before trying to make an algorithm faster, we should first understand the problem clearly.

What is a Peak?

A peak is an element that is greater than or equal to its neighbouring elements.

Example: a   b   c
Here, b is a peak if
b ≥ a
and
b ≥ c
Boundary Cases

The first and last elements have only one neighbour.

Example: a   b   c   d   e
a is a peak if a ≥ b
e is a peak if e ≥ d

Therefore, every element in an array can be checked using only its neighbouring values.

Important Observation

Initially, I thought the problem was asking for the largest element.

It is not.

The objective is simply:

Find any one peak.

There can be multiple peaks in the same array.

Straightforward Algorithm

The most basic solution is to scan the array from left to right
Start from the first element.

↓

Check whether it is a peak.

↓

If yes, stop.

↓

Otherwise move to the next element.

↓

Repeat until a peak is found.
This algorithm is easy to understand and always finds a peak.
Time Complexity

Suppose the array is
1 2 3 4 5 6 7 8 9
Every element must be checked before reaching the last peak.

Therefore, in the worst case,
Time Complexity = O(n)
where n is the number of elements in the array.

date 17 july 2026

Concept: O(n) vs O(log n) & Divide and Conquer
Why do we study Time Complexity?

When solving a problem, there can be many correct algorithms.

The real question is:

Which algorithm reaches the answer with the least amount of work?

Time complexity measures how the work grows as the input size grows.

1. O(n) – Checking One by One

Suppose we have 8 boxes.
□ □ □ □ □ □ □ □
We don't know where the answer is.

The simplest idea is:
Check Box 1

↓

If not found,
check Box 2

↓

Check Box 3

↓

...

↓

Check Box 8
In the worst case, every box must be checked.

If there are n boxes,
Worst Case = n checks

Time Complexity = O(n)
My Understanding

O(n) means the amount of work grows directly with the size of the problem.

Double the input,

↓

Almost double the work.

2. Can we be smarter?

Instead of checking every box, ask:

Can I remove half of the boxes without looking inside all of them?

If the answer is yes,

then the problem immediately becomes much smaller.

3. Divide and Conquer

Imagine 16 books.
📚 📚 📚 📚 📚 📚 📚 📚 📚 📚 📚 📚 📚 📚 📚 📚
Instead of searching every book,

look at the middle.

The middle tells us which half can be ignored.
16 Books

↓

Throw away half

↓

8 Books

↓

Throw away half

↓

4 Books

↓

Throw away half

↓

2 Books

↓

1 Book
We never searched all 16 books.

We kept making the problem smaller.

This idea is called
Divide and Conquer
Why is it called Divide and Conquer?

Because every step has two parts.

Divide

Break the large problem into a smaller one.
16

↓


8
Conquer

Solve only the smaller problem.

Repeat until the problem becomes so small that the answer is obvious.

O(log n)

Since the problem becomes half every time,

the number of steps is
16 → 8 → 4 → 2 → 1
Only 4 halvings.

For 1024 elements,
1024

↓

512

↓

256

↓

...

↓

1
Only about 10 halvings are needed.

That is why O(log n) is much faster than O(n) for large inputs

Connection with Peak Finding

The first Peak Finding algorithm is
Check every element

↓

Find a peak

↓

Time = O(n)
MIT then asks:

Can we find a peak by looking at only part of the array?

Instead of searching everything,

look at the middle.

The middle tells us which half must contain a peak.

Discard the other half.

Repeat the same process.

This changes

O(n)

↓

O(log n)
My Takeaway

When I first heard Divide and Conquer, I thought it meant dividing the problem into many pieces.

Now I understand its real idea:

The goal is not to divide for the sake of dividing. The goal is to keep eliminating the part of the problem that cannot contain the answer.

That is why algorithms like Binary Search and Peak Finding become much faster than checking every element.

I think this style is much closer to your learning process. It reads like a student building intuition rather than a polished article. It also connects directly to what Prof. Demaine is trying to teach instead of just defining Big-O.

# MIT 6.006 – Introduction to Algorithms
## Lecture 1 – Peak Finding (Part 2)

> **Date:** 03 August 2026
>
> *Personal Learning Notes by Shivendra Pratap Chandra*

---

# Today's Goal

Today I revised the basic idea of **Divide & Conquer** and started understanding **2D Peak Finding**.

Instead of finishing the lecture, I focused on understanding **why the algorithm chooses only one direction** and how the concept extends from 1D to 2D.

---

# 1. The Immediate Neighbour Rule ⭐

The biggest takeaway today was:

> **The immediate neighbour gives the clue.**

Example

```
2   4   6   8   11   7   5
            ↑
```

The middle element is **8**.

Instead of checking the whole array, I only compare:

- Left neighbour = 6
- Right neighbour = 11

Since **11 > 8**, the algorithm searches only the **right half**.

The neighbour itself is not necessarily the peak.

It simply tells me **which half must contain a peak.**

---

# 2. Why Only One Side?

Initially I wondered:

> Why not search both halves?

The answer is simple.

If an immediate neighbour is larger, then a peak is guaranteed somewhere in that direction.

Searching the opposite half only wastes time.

This is exactly why Divide & Conquer reduces the search space by half every step.

---

# 3. Finding the Middle (Floor Rule)

The middle index is calculated using

```python
mid = (low + high) // 2
```

or mathematically

```
floor((low + high) / 2)
```

### Example (Odd)

```
1 2 3 4 5 6 7 8 9
```

```
mid = floor((1+9)/2)

mid = 5
```

The search starts from the **5th element**.

---

### Example (Even)

```
1 2 3 4
```

```
mid = floor((1+4)/2)

mid = 2
```

Even though there are two middle positions, the algorithm consistently chooses one (lower middle in this example).

---

# 4. Moving from 1D to 2D

A 2D Peak has four neighbours.

```
      Up
       ↑

Left  Peak  Right

       ↓
     Down
```

Unlike 1D, I now have to think in four directions.

---

# 5. My Biggest Confusion Today

I initially thought that in a matrix we first choose a **row**.

That is **wrong.**

The algorithm actually starts by choosing the **middle column**.

The row is discovered automatically later.

---

# 6. 5 × 5 Example

```
        C1 C2 C3 C4 C5

R1

R2

R3

R4

R5
```

There are **5 columns**.

```
middle column

= floor((1+5)/2)

= 3
```

So the algorithm first chooses **Column 3**.

Then it scans only that column.

Example

```
5
7
18
6
4
```

Maximum = **18**

This automatically tells me the row.

Current position becomes

```
(Row 3, Column 3)
```

---

# 7. 4 × 4 Example

```
        C1 C2 C3 C4

R1

R2

R3

R4
```

There are **4 columns**.

```
middle column

= floor((1+4)/2)

= 2
```

So the algorithm starts from **Column 2**.

Again, it scans only that column and finds its maximum.

---

# My Learning

I finally understood that the algorithm **never searches the whole matrix** for the largest number.

Instead it

1. Chooses the middle column.
2. Finds the maximum only in that column.
3. Uses that position as the current point.

---

# Questions Still Remaining

- Why does choosing the **maximum** make the algorithm correct?
- Why do we compare only **left** and **right** neighbours after finding the maximum?
- How does this guarantee that the correct half is selected?
- Why does the first 2D algorithm fail?

These are the topics I'll complete in the next study session.

---

## Personal Takeaway

Today's biggest lesson wasn't Peak Finding.

It was understanding that **algorithms don't try to check everything**.

They look for a **small clue** that allows them to safely ignore a large part of the problem.

For Peak Finding:

> **Immediate neighbour → Clue (1D)**

> **Maximum of middle column → Starting point (2D)**
> 
## Date: 05 August 2026

# Lecture 1 – Peak Finding (Part 3) | Completing the 2D Peak Finding Algorithm

Today I completed the remaining concepts of 2D Peak Finding. Most of today's session was spent understanding **why the algorithm works**, rather than learning a new algorithm.

---

# Attempt #2 – A Better 2D Peak Finding Algorithm

The improved algorithm follows these steps.

```
Choose the middle column

↓

Find the maximum element in that column

↓

Compare only its left and right neighbours

↓

If the left neighbour is larger,
search the left half.

If the right neighbour is larger,
search the right half.

Otherwise,

the current element is a 2D Peak.
```

Initially this felt strange because I thought the algorithm should compare every surrounding element.

Later I realised that it does not need to.

---

# Why is the Maximum of the Middle Column Chosen?

This was the biggest question I had.

Suppose the middle column contains

```
5

7

18

6

4
```

The algorithm chooses **18**, because it is the maximum of the entire column.

Now only the left and right neighbours are compared.

Example

```
15   18   20
```

Since

```
20 > 18
```

the algorithm searches only the right half.

---

# The Important Observation

I initially thought

> "What if there is an even larger value somewhere else in the matrix?"

Then I realised that the objective is **not to find the largest element**.

The objective is simply to find **any one 2D Peak**.

A larger immediate neighbour only tells us **which half is guaranteed to contain a peak.**

---

# Why Don't We Compare Up and Down?

This confused me for a long time.

The answer is surprisingly simple.

Before comparing neighbours,

the algorithm already selected the **largest element in the middle column.**

Therefore,

```
Current ≥ Up

Current ≥ Down
```

automatically.

The only remaining comparisons are

- Left
- Right

If neither neighbour is larger,

the current element is already greater than or equal to all four neighbours.

Therefore,

it is a valid **2D Peak.**

---

# Running Time (Intuition)

The mathematical proof using recurrence

```
T(m) = T(m/2) + O(n)
```

was difficult for me to fully understand today.

Instead of memorising the formula, I focused on the intuition.

At every recursive step,

- scan only one complete column to find its maximum,
- discard half of the remaining columns,
- repeat the process.

The important lesson is not the formula itself, but the fact that the search space keeps becoming smaller after every step.

I will revisit the recurrence later after gaining more experience with recursion.

---

# My Biggest Learning from Lecture 1

Initially I thought algorithms become faster because computers are fast.

Now I realise they become faster because they **avoid unnecessary work.**

Instead of checking every possible position,

they use a small clue to eliminate a large part of the problem.

For Peak Finding,

that clue is

- the immediate neighbour in 1D,
- the maximum of the middle column in 2D.

---

# Lecture 1 Summary

✔ What is a Peak?

✔ O(n) Peak Finding

✔ Divide and Conquer

✔ Immediate Neighbour Rule

✔ 2D Peak Finding

✔ Choosing the Maximum of the Middle Column

✔ Why Only Left and Right Neighbours Matter

✔ Basic intuition of the running time

---

## Personal Reflection

Lecture 1 was much harder than I expected.

The algorithm itself was not difficult, but understanding **why it works** took several study sessions.

I realised that learning algorithms is less about memorising code and more about developing a way of thinking.

Instead of solving every part of a problem, a good algorithm first asks:

> **"Which part of the problem can I safely ignore?"**

That idea is probably the most valuable lesson I learned from this lecture.
# MIT 6.006 — Lecture 2: Data Structures

## Data Structure

A data structure is a way to store data together with algorithms that support operations on that data.

For example, if we store:

[10, 20, 30, 40, 50]

we may want to:
- find an item
- add an item
- remove an item
- replace an item
- access an item at a particular position

The data structure gives us a way to organize the data so these operations can be performed.

---

## Interface vs Data Structure

This was one of the important ideas in the beginning of the lecture.

### Interface

An interface specifies **what operations are supported**.

It tells us what we expect the data structure to be able to do.

So:

Interface = WHAT can I do?

MIT calls this the **specification** and considers it the problem.

Example:

Suppose we want a collection that supports:

- get an item
- insert an item
- delete an item

These operations describe the interface.

The interface does not tell us how the data is stored internally.

---

### Data Structure

A data structure describes **how the operations are actually supported**.

So:

Data Structure = HOW do we make it work?

MIT calls this the **representation** and considers it the solution.

For example:

Interface:

"Give me the item at position 5."

↓

Data structure:

Array

↓

The array can directly access the required position.

---

## Simple Difference

Interface
↓
WHAT operations do we support?

Data Structure
↓
HOW do we implement those operations?

This distinction is important because the same interface can be implemented using different data structures.

---

## Main Interfaces in MIT 6.006

The course mainly studies two interfaces:

1. Sequence
2. Set

We started with the Sequence interface.

---

## Sequence Interface

A Sequence maintains a collection of items where their **order/position matters**.

Example:

[10, 20, 30, 40, 50]

Using zero indexing:

  0   1   2   3   4
  ↓   ↓   ↓   ↓   ↓
[10, 20, 30, 40, 50]

The position of an item is important.

For example:

get_at(2)

returns:

30

The Sequence interface defines operations that we want the sequence to support.

We will study these operations and then see how different data structures can implement the Sequence.

---

## My Understanding So Far

The main idea I understood from the beginning of Lecture 2 is:

Interface tells us **WHAT we want the data structure to do**.

Data structure tells us **HOW we actually store/organize the data to make those operations work**.

Sequence is an interface where the **position/order of items matters**.

Next, the lecture explains the actual Sequence operations and how an Array can be used to implement them.


## Sequence Operations

A Sequence supports different operations for working with the stored items.

Example:

[10, 20, 30, 40]

  0   1   2   3

### 1. get_at(i)

`get_at(i)` returns the item stored at position `i`.

Example:

```python
sequence = [10, 20, 30, 40]

print(sequence[2])
Output:30
The sequence does not change.

2. set_at(i, x)

set_at(i, x) replaces the item at position i with x.

Example:
sequence = [10, 20, 30, 40]

sequence[2] = 99

print(sequence
Output:
[10, 20, 99, 40]
The number of items remains the same.

Static Operations

The following operations do not change the number of stored items:

get_at(i)
set_at(i, x)
iter_seq()
Dynamic Operations

Dynamic operations change the number of items stored in the sequence.

3. insert_at(i, x)

insert_at(i, x) adds x at position i.

Example:sequence = [10, 20, 30, 40]

sequence.insert(2, 99)

print(sequence)
[10, 20, 99, 30, 40]
The old items after position 2 move to the right.

The number of items increases by 1.

4. delete_at(i)

delete_at(i) removes the item at position i.

Example:
sequence = [10, 20, 30, 40]

del sequence[2]

print(sequence)
[10, 20, 40]
he items after the deleted position move to the left.

The number of items decreases by 1.

Operations at the Beginning and End
5. insert_first(x)

Adds an item to the beginning of the sequence.
sequence = [10, 20, 30, 40]

sequence.insert(0, 5)

print(sequence)Output:

[5, 10, 20, 30, 40]
6. delete_first()

Removes the first item.

sequence = [10, 20, 30, 40]

del sequence[0]

print(sequence)

Output:

[20, 30, 40]
7. insert_last(x)

Adds an item to the end of the sequence.

sequence = [10, 20, 30, 40]

sequence.append(50)

print(sequence)

Output:

[10, 20, 30, 40, 50]
8. delete_last()

Removes the last item.

sequence = [10, 20, 30, 40]

sequence.pop()

print(sequence)

Output:

[10, 20, 30]
Sequence Operations — Summary
Static
get_at(i)
set_at(i, x)
iter_seq()

These do not change the number of stored items.

Dynamic
insert_at(i, x)
delete_at(i)

insert_first(x)
delete_first()

insert_last(x)
delete_last()

These change the number of stored items.

My Understanding

I practiced all eight Sequence operations using Python lists.

The main distinction is:

get_at → get an existing item
set_at → replace an existing item
insert → add an item
delete → remove an item

get_at and set_at do not change the size of the sequence.

Insertion and deletion change the size of the sequence.

I also noticed that when inserting or deleting from the middle or beginning, other items may have to move.

This leads to the next question in the lecture:

# MIT 6.006 — Lecture 2: Data Structures
## Sequence Implementations — Array, Linked List, Dynamic Array

### 1. Array Sequence

An array stores sequence items in contiguous indexed positions.

Example:

[10][20][30][40]
  0   1   2   3

Because the index directly identifies the position, accessing an item by index is fast.

- `get_at(i)` → Θ(1)
- `set_at(i, x)` → Θ(1)

However, insertion or deletion at a position may require shifting many existing items.

For example, inserting `99` between `20` and `30`:

Before:

[10][20][30][40]

After:

[10][20][99][30][40]

The items after the insertion position must be shifted to make space.

Therefore, insertion/deletion at arbitrary positions can take Θ(n).

---

### 2. Linked List Sequence

A linked list represents a sequence using nodes connected by pointers.

Example:

10 → 20 → 30 → 40

Each node contains an item and a pointer such as `next` to the next node.

Unlike an array, we cannot directly jump to an arbitrary index.

To reach `30`, we follow the links:

10 → 20 → 30

So accessing an arbitrary position requires following the chain.

The important idea is:

- Array → direct access using an index
- Linked list → follow `next` pointers

Linked lists are useful when items need to be inserted or deleted by changing links rather than shifting a large block of array elements.

---

### 3. Dynamic Array

A dynamic array uses an array but allows its capacity to change when necessary.

Suppose the array becomes full:

[10][20][30][40]

To insert another item, we cannot simply place it after the array because there is no available position.

Instead:

1. Create a larger array.
2. Copy the existing items.
3. Continue using the new array.
4. Insert the new item.

Conceptually:

[10][20][30][40]
        ↓
create larger array
        ↓
[10][20][30][40][ ][ ][ ][ ]

The resize operation itself can take Θ(n) because the existing items must be copied.

However, resizing does not happen on every insertion.

---

### 4. Amortized Analysis

A single dynamic-array resize can be expensive because many elements may need to be copied.

But resizing happens only occasionally.

If the array grows geometrically, many cheap insertions occur between expensive resizing operations.

Therefore, although one particular insertion may cost Θ(n), the insertion-at-the-end operation has Θ(1) amortized cost.

The important idea:

> An occasional expensive operation can be spread over many cheap operations.

---

### 5. Dynamic Array Deletion and Shrinking

Dynamic arrays can also become too empty after repeated deletions.

Example:

Capacity = 8

[ A ][ B ][   ][   ][   ][   ][   ][   ]

Only 2 of 8 spaces contain items.

Keeping a very large array for only a few items wastes space, so the array can eventually shrink.

Shrinking requires creating a smaller array and copying the remaining items, so a single shrinking operation can also be expensive.

However, we should not shrink immediately after every deletion or make the new array exactly the size of the current data.

Otherwise, alternating operations could cause:

delete → shrink → insert → grow → delete → shrink → insert → grow

This would cause repeated expensive resizing.

---

### 6. Deletion Threshold `r_d` and Target Fill Ratio `r_i`

`r_d` represents the deletion threshold.

It answers:

> When has the array become sufficiently empty that we should shrink?

`r_i` represents the target fill ratio after resizing.

It answers:

> After shrinking, how full should the new array be?

We choose:

`r_d < r_i`

This creates a buffer of unused capacity after shrinking.

Example:

Suppose:

Capacity = 8

[ A ][ B ][   ][   ][   ][   ][   ][   ]

When the array becomes sufficiently empty, we might shrink it to:

[ A ][ B ][   ][   ]

Now there is still spare capacity for future insertions.

The purpose is to avoid immediately alternating between shrinking and growing.

Important mental model:

- `r_d` = when to shrink
- `r_i` = how much capacity to leave after shrinking
- `r_d < r_i` = creates a buffer between resizing operations

The exact mathematical threshold analysis is less important for the first pass than understanding why the buffer is necessary.

---

### 7. Array vs Linked List vs Dynamic Array

#### Array

Main idea:

> Direct access by index.

[10][20][30][40]
 0   1   2   3

Good for indexed access, but insertion/deletion may require shifting items.

#### Linked List

Main idea:

> Follow pointers from node to node.

10 → 20 → 30 → 40

Good for operations that can be performed by changing links, but arbitrary indexed access requires traversing the list.

#### Dynamic Array

Main idea:

> Array indexing + resizing.

It retains fast indexed access while allowing the sequence to grow and shrink.

Appending/removing at the end can be efficient, with resizing handled occasionally.

Python's `list` is implemented as a dynamic array.

---

## Key Concepts to Remember

1. Array → direct index access.
2. Linked list → nodes connected by pointers.
3. Dynamic array → resizable array.
4. Array insertion/deletion can require shifting items.
5. Dynamic-array resizing can require copying items.
6. A single resize can be expensive.
7. Amortized analysis spreads occasional expensive work across many cheap operations.
8. Dynamic arrays need both growth and shrinking strategies.
9. `r_d` tells us when the array is too empty and should shrink.
10. `r_i` tells us how much capacity to provide after shrinking.
11. Keeping `r_d < r_i` prevents repeated grow/shrink operations.

