# [Part 2](https://adventofcode.com/2023/day/2#part2)

![Day 2 is so fking hard](https://preview.redd.it/5m7cnre6ht3c1.jpg?width=960&crop=smart&auto=webp&s=20bd30f5c0cee3d2aae2768a304794165f42b4bd)

This one seems especially challenging.

While many people thought of replacing all occurrences of numbers with the actual number, it does not actually solve this question. For instance, a string `2eightwo` will get processed into `28wo` and produce an answer of 28. However, the actual answer is 22 because the last occurrence of a number is the "two" at the very end.

**Our solution**:

Use markers. Using the same example, `2eightwo` can be marked as:

```
[0] Number 2 @ position 0
[1] Number 8 @ position 1
[2] Number 2 @ position 5
```

Simple enough, the first digit is 2, and the last digit is also 2, so the answer is 22. This is an elegant solution to the problem for the following reasons:

1. It can be implemented cleanly using procedural code.
2. The full list of positions doesn't need to be stored, eliminating the need for a HashMap and increasing efficiency.
3. It feels cool to talk about.

**Our implementation**

Since we can ignore all the values in the middle, we can just store the first and the current latest number as we check the line character by character. When checking each character, it would be intuitive to deal with a number character and to match the next several characters for a number string.

This implementation can be fully procedural with just some loops and conditions, and some u8 instead of a HashMap (array). You can see our example implementation in [zig](https://github.com/Chiissu/AOC-2023/blob/zig/day1-p2/src/main.zig) or [go](https://github.com/Chiissu/AOC-2023/blob/go/1/pt2/main.go).