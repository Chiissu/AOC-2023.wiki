# [Part 1](https://adventofcode.com/2023/day/3)

![Difficulty is all over the place](https://preview.redd.it/etb8fgoot14c1.jpg?width=640&crop=smart&auto=webp&s=d1b28a597e039d063832a6b5df18a3feae02685d)

As simple as this challenge sounds, it is undoubtedly very challenging. When considering a more higher-level way of representing everything, we came up with the idea of splitting our implementation into two parts: creating an abstract representation of the schematic and identifying valid part numbers. For the abstraction, we aim to achieve the following:

- The schematic as a 2D array (for easy indexing)
- A list of part numbers and their respective locations

Once everything is abstracted in step 1, we can proceed to validate part numbers. For each potential part number, we use its location and length to create an area to scan for a part symbol, like this:

```
🔍🔍🔍🔍🔍
🔍4️⃣2️⃣0️⃣🔍
🔍🔍🔍🔍🔍
```

If there is a part symbol in the 🔍 area, then the part number is valid and can be added to the list of results. You can view our example implementation in [zig](https://github.com/Chiissu/AOC-2023/blob/zig/day3/src/main.zig).

# [Part 2](https://adventofcode.com/2023/day/3#part2)

Now that we have the answer to part 1, we can use the existing code to solve part 2. When searching the area, we are now looking for a gear symbol and its position. When one is found, the gear's location is stored in a HashMap. Any two numbers with duplicate gear positions are valid gear numbers, and the result can be found. You can see our example implementation in [zig](https://github.com/Chiissu/AOC-2023/blob/zig/day3-p2/src/main.zig).