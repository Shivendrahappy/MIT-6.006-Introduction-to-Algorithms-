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
