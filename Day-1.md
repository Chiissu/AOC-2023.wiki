# Part 2

This one seems especially challenging. 

While many people thought of replacing all occurrences of numbers with the actual number, it does not actually solves this question. For instance, a string `2eightwo` will get processed into `28wo` and produce an answer of 28. However, the actual answer is 22 because the last occurrence of a number is the "two" at the very end. 

**My solution**: 

Use markers. Using the same example, `2eightwo` can be converted to: 

```
2 @ position 0
8 @ position 1
2 @ position 5
```

Simple enough, the first digit is 2 and the last digit is also 2, so the answer is 22. This is an elegant solution to the problem because of the following reasons:

1. It can be implemented cleanly using procedural code
2. The full list of positions doesn't need to be stored, eliminating the need for HashMap and increase efficiency
3. It feels cool to talk about

**My implementation**

Since we can ignore all the positions (except for the first) and anything in the middle, we can just store the first and the current last value. When checking the each character, it would be intuitive to deal with a number character and matching the next several characters for a number string. If there is a number at the given position, update the first number if not already set, and update the last number. After all the characters are iterated through, the first and last number can be found.

This implementation can be fully procedural with just some loops and conditions, and there's no need for a HashMap (array). You can see the example implementation in [[zig](https://github.com/Chiissu/AOC-2023/blob/zig/day1-p2/src/main.zig)].