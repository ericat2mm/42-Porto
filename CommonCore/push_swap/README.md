<h1 align="center"> 🧩 push_swap </h1>

<h2 align="center"> Sorting algorithm project from the 42 School Common Core. </h2>

The objective is to sort a sequence of integers in ascending order using two stacks and a restricted set of operations, while minimising the total number of instructions.

The project focuses on algorithm design, complexity analysis, stack manipulation, parsing and optimization.

------------------------------------------

<h2> 🎯 Project Objectives</h2>

* Sort a sequence of integers using two stacks: `stack_a` and `stack_b`.
* Implement sorting logic without using standard sorting functions.
* Handle different input formats and validate all arguments.
* Detect invalid input, duplicate values and integer overflow.
* Optimize the number of operations required to sort the stack.
* Implemente specialized sorting algorithms for small inputs and an efficient strategy for larger datasets.

-------------------------------------------

<h2> 🧠 Algorithm Overview </h2>

The program follows a structured workflow:
   1. Initialize `stack_a` e `stack_b`.
   2. Parse and validate the input arguments.
   3. Convert the input values and insert them into `stack_a`.
   4. Check for syntax errors, duplicate values and integer overflow.
   5. Verify whether `stack_a` is already sorted.
   6. Select the appropriate sorting algorithm according to the number of elements:
      - `sort_three`
        * specialised algorithm for three elements.
      - `sort_five`
        * optimizes approach for small stacks.
      - `big_sort`
        * Turkish Algorithm for larger datasets.
       
This approach avoids unnecessary operations and adapts the sorting strategy to the size of the input.

---

<h2> 🧮 Turkish Algorithm </h2>

The Turkish Algorithm is a cost-based sorting strategy that evaluates the number of operations required to move each element between stacks.

Instead of moving elements arbitrarily, the algorithm calculates insertion targets and select the cheapest candidate at each step.

<h3> → Phase 1: Push from `stack_a` to `stack_b`</h3>

* Repeatedly move elements from `stack_a` to `stack_b` until three elements remain in `stack_a`.
* For each candidate, determine its ideal insertion position in `stack_b`.
* The target is the closest smaller value in `stack_b` become the target.
* Calculate the total cost of moving the candidate:
  - Rotations required in `stack_a`.
  - Rotations required in `stack_b`.
  - Combined rotations when both stacks can be rotated simultaneously.
* Select the element with the lowest total cost and perform the required operations.

<h3> → Phase 2: Sort the remaining elements </h3>

Once only three elements remain in `stack_a`, use the specialised sort_three algorithm to sort them.

<h3> → Phase 3: Push from `stack_b` back to `stack_a`</h3>

* Determine the ideal insertion position in `stack_a` for each element in `stack_b`.
* The target is the closest larger value.
* If no large value exists, the smallest value in `stack_a` becomes the target.
* Calculate the required rotation cost and move the elements back in the correct order.
* Repeat until `stack_b` is empty.

<h3> → Phase 4: Final alignment</h3>
   
Rotate `stack_a` until its smallest element is t the top.

The results is fully sorted stack in ascending order, with the operation out reduced through cost-based movement and combined rotations.

---------------------------------------

<h2> ⚙️ Main Functions </h2>

<h3> 🔍 Algorithm Utilities </h3>

| Function        | Description                                                                 |
|----------------|--------------------------------------------------------------------------|
| `stack_size`   | Returns the number of elements in a stack.                               |
| `get_biggest`  | Finds the largest value in a stack.                                      |
| `sorted`       | Checks whether the stack is sorted.                                      |
| `get_position` | Returns the position of a specific value.                                |

<h3> 🧠 Sorting Algorithms </h3>

| Function           | Description                                                               |
|--------------------|---------------------------------------------------------------------------|
| `sort_three`       | Sorts three elements using swaps and rotations.                           |
| `sort_five`        | Uses `stack_b` to isolate selected elements before sorting the remaining three |
| `big_sort`         | Implements the Turkish Algorithm for larger datasets.                     |
| `sort_until_three` | Moves elements to `stack_b` until three elements remain in `stack_a`.     |
| `back_to_a`        | Moves elements back from `stack_b` into their correct positions in `stack_a`. |

<h3> 🛠️ Big Sort Utilities </h3>

| Function        | Description                                                                  |
|-----------------|------------------------------------------------------------------------------|
| `get_tar_val_a` | Finds the ideal insertion target in `stack_a` for an element from `stack_b`. |
| `get_tar_val_b` | Finds the ideal insertion target in `stack_b` for an element from `stack_a`. |
| `get_cheapest`  | Selects the element with the lowest calculates movement cost.                |
| `get_total`     | Calculates the combined rotation cost for both stacks.                       |
| `target_dist`   | Calculates the rotations required to reach a target position.                |

<h3> 📦 Insert Stacks </h3>

| Function           | Description                                                            |
|--------------------|------------------------------------------------------------------------|
| `create`           | Creates a stack node from an input string.                             |
| `insert_to_stacks` | Insert parsed values into `stack_a` using `insert_to_last`.            |
| `insert_to_last`   | Adds a node to the end of a stack.                                     |
| `free_stacks`      | Rleases the memory allocated for the stacks.                           |

---------------------------------------------------------

<h2> 🚀 Program Workflow</h2>

<h3> → main </h3>

1. Initializes `stack_a` e `stack_b`.
2. Processes the input arguments.
3. Validates and converts the input values.
4. Creates the initial stack.
5. Checks whether the stack is already sorted.
6. Calls push_swap if sorting is required.

<h3> → push_swap </h3>

Selects the appropriate sorting strategy based on the number of elements in `stack_a`.

* Small inputs use specialised sorting algorithms.
* Larger inputs are handled by `big_sort`, which applies the Turkish Algorithm. 

---------------------------------------------------------

<h2> 🔁 Stack Operations </h2>
The project uses a restricted set of operations to manipulate the two stacks.

<h3> → 🔃 Push Operations </h3>

| Operation | Description                                        |
|-----------|----------------------------------------------------|
| `pa`      | Pushes the top element of `stack_b` onto `stack_a` |
| `pb`      | Pushes the top element of `stack_a` onto `stack_b` |

<h3> → 🔁 Reverse Rotate Operatios </h3>

| Operation | Description                                     |
|-----------|-------------------------------------------------|
| `rra`     | Moves the last element of `stack_a` to the top. |
| `rrb`     | Moves the last element of `stack_b` to the top. |
| `rrr`     | Performs rra and rrb simultaneously.            |

<h3> → 🔄 Rotate Operations </h3>

| Operation | Description                                     |
|-----------|-------------------------------------------------|
| `ra`      | Moves the last element of `stack_a` to the top. |       
| `rb`      | Moves the last element of `stack_b` to the top. |
| `rr`      | Performs `ra` and `rb` simultaneously.          |

<h3> → 🔁 Swap Operations </h3>

| Operation | Description                                |
|-----------|--------------------------------------------|
| `sa`      | Swaps the first two elements of `stack_a`. |
| `sb`      | Swaps the first two elements of `stack_b`. |
| `ss`      | Performs `sa` and `sb` simultaneously.     |

----------------------------------------------------------

<h2> 🛠️ Skills Developed</h2>

* Algorithm design and optimization.
* data structures and linked-list manipulation.
* Stack operations and movement cost calculation.
* Input parsing and error handling.
* Memory management in C.
* Problem-solving under strict constraints.
* Complexity awareness and performance optimization.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f39acd80-0753-44b6-ac27-1d22996dba9d" />


----------------------------------------------------------

<h2>💡 Key Takeaways </h2>

The **push_swap** project demonstrate how algorithmic strategy and operation cost analysis can significantly improve sorting efficiency under strict constraints.

It combines data structure manipulation, mathematical reasoning and low-level programming to produce an optimised sorting solution.
