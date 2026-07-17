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

