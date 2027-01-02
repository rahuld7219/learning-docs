# Introduction

# Introduction to big O

Big O is a notation used to describe the **computational complexity** of an algorithm. The computational complexity of an algorithm is split into two parts: time complexity and space complexity.   
Time complexity: as the input size grows, how much longer does the algorithm take to complete

Space complexity: as the input size grows, how much more memory does the algorithm use.

We define computational complexity in terms of **growth**. The point of complexity is to analyze the algorithm as the **input changes,** that’s why constants are taken and ignored in our Big O, etc. notation. Imagine that  Algorithm A uses approximately *n* operations and algorithm B uses approximately 5*n* operations. We don't care that algorithm B is 5x slower than algorithm A. For both algorithms, as the input size increases, the number of operations required increases **linearly;** that's what we care about**(i.e the rate of change or growth)**. Thus, both algorithms are 𝑂(𝑛)

In the context of LeetCode, there are some common assumptions that we make. When dealing with integers, the larger the integer, the more time operations like addition, multiplication, or printing will take. While this is relevant in theory, we typically ignore this fact because the difference is practically very small, and treat all integers the same. If you are given an array of integers as an input, the only variable you would use is 𝑛  
*n* to denote the length of the array. Technically, you *could* introduce another variable, let's say 𝑘 which denotes the average value of the integers in the array. However, nobody does this.

 we ignore all terms except the most powerful one. For example,   
 *![][image1]*  
Why? Because as *n* tends to infinity, 2𝑛 becomes so large that the other two terms are effectively zero in comparison.

Note that a constant time complexity doesn't necessarily mean that an algorithm is fast 𝑂(5000000)=𝑂(1), it just means that its runtime is independent of the input size.  
It means that the algorithm ALWAYS uses the same amount of resources, regardless of the input

For O(log n), typically, the base of the logarithm will be 2. However, the base of the logarithm [doesn't actually matter](https://stackoverflow.com/questions/1569702/is-big-ologn-log-base-e/1569710#1569710) for big O, since all logarithms are related by a constant factor.  
![][image2]  
*O*(log *n*) means that somewhere in your algorithm, the input is being reduced by a percentage at every step, for eg, in binary search at each step, we are reducing our search space by 50%, which gives us a logarithmic time complexity.

We **never count** the **space** used by the **input** (it is bad practice to modify the input), and usually don't count the space used by the **output** (the answer) unless an interviewer asks us to.

An **in-place algorithm** is an [algorithm](https://en.wikipedia.org/wiki/Algorithm) that operates directly on the input [data structure](https://en.wikipedia.org/wiki/Data_structure) without requiring extra space proportional to the input size.

# Introduction to recursion

Where recursion shines is when you use it to break down a problem into "subproblems", whose solutions can then be combined to solve the original problem.  
the most common use of recursion \- you have your recursive function return the answer to the problem you're trying to solve for a given input.

For recursion first determine: **Recurrence relation**(an equation that connects the terms together) and **base case**

# Arrays and strings

Technically, an array can't be resized. A dynamic array, or list, can be. In the context of algorithm problems, usually when people talk about arrays, they are referring to dynamic arrays. In this entire course, we will be talking about dynamic arrays/lists, but we will just use the word "array".  
Similarly, strings are implemented differently between languages. In Python and Java, they are immutable. In C++, they are mutable

**Amortized analysis** refers to determining the time-averaged running time for a sequence of operations.  It is different from what is commonly referred to as average case analysis, because amortized analysis does not make any assumption about the distribution of the data values, whereas average case analysis assumes the data are not "bad" (e.g., some sorting algorithms do well on "average" over all input orderings but very badly on certain input orderings).  That is, amortized analysis is a worst case analysis, but for a sequence of operations, rather than for individual operations. The motivation for amortized analysis is to better understand the running time of certain techniques, where standard worst case analysis provides an overly pessimistic bound.  Amortized analysis generally applies to a method that consists of a sequence of operations, where the vast majority of the operations are cheap, but some of the operations are expensive.

1. # Two pointers

   It involves having two integer variables that both move along an iterable.

   **function fn(arr):**

       **left \= 0**

       **right \= arr.length \- 1**

   

       **while left \< right:**

           **Do some logic here depending on the problem**

           **Do some more logic here to decide on one of the following:**

               **1\. left++**

               **2\. right--**

               **3\. Both left++ and right--**

The strength of this technique is that we will never have more than 𝑂(𝑛) iterations for the while loop.  
2 Pointers is just an idea, the way 2 pointers initialize and move can vary, the pointers can run on the **same** or **different** iterables.  
Two pointers just refers to using two integer variables to move along some iterables.  
There are even problems that make use of "three pointers".

2. # Sliding window

![][image3]  
A sliding window is actually implemented using two pointers\! Right pointer use to expand the window and left pointer use to contract a window

* ## When should we use sliding window?

  There is a very common group of problems involving subarrays that can be solved efficiently with sliding window.  
  **First**, the problem will either explicitly or implicitly define criteria that make a subarray "valid". Like the sum of the subarray(constraint metric) is less than or equal to 10  (numeric restriction on the constraint metric)  
  **Second**, the problem will ask you to find valid subarrays in some way, like best valid subarray, subarray better than another, longest valid subarray, number of valid subarrays.  
    
  Whenever a problem description talks about subarrays, you should figure out if sliding window is a good option by analyzing the problem description. If you can find the things mentioned above, then it's a good bet.

Some problem statement to better understand what sliding window problems look like:

- Find the longest subarray with a sum less than or equal to k  
- Find the longest substring that has at most one "0"  
- Find the number of subarrays that have a product less than k


**The main idea behind a sliding window is to consider only valid subarrays/substrings.**

**![][image4]**  
**Here's some pseudocode for a general template:**

**function fn(arr):**  
    **left \= 0**  
    **for (int right \= 0; right \< arr.length; right++):** // to move the right  
        **Do some logic to "add" element at arr\[right\] to window**

        **while WINDOW\_IS\_INVALID:** // to move the left  
            **Do some logic to "remove" element at arr\[left\] from window**  
            **left++**

        **Do some logic to update the answer**

**![][image5]**

* ## Why is sliding window efficient?

  For any array, how many subarrays are there? If the array has a length of n, there are n subarrays of length 1\. Then there are n \- 1 subarrays of length 2 (every index except the last one can be a starting index), n \- 2 subarrays of length 3 and so on until there is only 1 subarray of length n. This means there are ![][image6]![][image7]​ subarrays

  In terms of time complexity, any algorithm that looks at every subarray will be at least  𝑂(𝑛2) which is usually too slow. A sliding window guarantees a maximum of 2n window iterations \- the right pointer can move n times and the left pointer can move n times. This means if the logic done for each window is O(1), sliding window algorithms run in O(n), which is much faster.


**TRICK:** a neat math trick to calculate the **number of subarrays**: For this find out how many valid windows end at index right for each valid window/subarray.

* ## Fixed window size

  Here, we build an initial window of length k and then slide it along the array. Add and remove one element at a time to make sure the window stays size k. If we are adding the value at i, then we need to remove the value at i \- k.  
  **function fn(arr, k):**  
      **curr \= some data to track the window**  
    
      // build the first window  
      **for (int i \= 0; i \< k; i++)**  
          **Do something with curr or other variables to build first window**  
    
      **ans \= answer variable, probably equal to curr here depending on the problem**  
      **for (int i \= k; i \< arr.length; i++)**  
          **Add arr\[i\] to window**  
          **Remove arr\[i \- k\] from window**  
          **Update ans**  
      **return ans**

**NOTE:** For many of the problems the sliding window works only for the positive integers (i.e., Natural numbers)

3. # Prefix sum

   When a subarray starts at index 0, it is considered a "prefix" of the array.  
   Prefix sums allow us to find the sum of **any** subarray in 𝑂(1).  If we want the sum of the subarray from i to j (inclusive), then the answer is prefix\[j\] \- prefix\[i \- 1\], or prefix\[j\] \- prefix\[i\] \+ nums\[i\] if you don't want to deal with the out of bounds case when i \= 0.

**![][image8]**

A prefix sum is a great tool whenever a problem involves sums of a subarray. It only costs O(n) to build but allows all future subarray queries to be O(1).

Building a prefix sum is a form of pre-processing. Pre-processing is a useful strategy in a variety of problems where we store pre-computed data in a data structure before running the main logic of our algorithm. While it takes some time to pre-process, it's an investment that will save us a huge amount of time during the main parts of the algorithm.

**Note:** This is not just for sum, we can do this for any operation which have complement operation like for \* and / as / is complement of \*. We need to analyze first.

**Example 2: 2270\. Number of Ways to Split Array**  
Given an integer array nums, find the number of ways to split the array into two parts so that the first section has a sum greater than or equal to the sum of the second section. The second section should have at least one number.

# O(n) string building

In most languages, strings are immutable. This means concatenating a single character to a string is an ***O*****(*n*) operation.**  
Many problems will ask you to return a string, and usually, this string will be built during the algorithm. Let's say the final string is of length n and we build it one character at a time with concatenation. The operations needed at each step would be 1 \+ 2 \+ 3 \+ ... \+ n. which leads to **𝑂(𝑛2)** operations. Hence, simple concatenation will result in an **𝑂(𝑛2)** time complexity if you are using a language where strings are immutable. There are better ways to build strings in just O(n) time.

In Java: Use **StringBuilder** class:

- concatenation is O(1) per character. Building takes total O(n) instead of O(n2)  
- Converting to string using toString() takes O(n)  
- Total: O(n) \+ O(n) \= O(n)

# Subarrays/substrings, subsequences, and subsets

## 

## Subarrays/substrings

If a problem has explicit constraints such as:

* Sum greater than or less than k  
* Limits on what is contained, such as the maximum of k unique elements or no duplicates allowed

And/or asks for:

* Minimum or maximum length  
* Number of subarrays/substrings  
* Max or minimum sum

Think about a sliding window. Note that not all problems with these characteristics should be solved with a sliding window, and not all sliding window problems have these characteristics. These characteristics should only be used as a general guideline.

- If a problem's input is an integer array and you find yourself needing to calculate multiple subarray sums, consider building a prefix sum.

- The size of a subarray between i and j (inclusive) is j \- i \+ 1. This is also the number of subarrays that end at j, starting from i or later.

## Subsequences

Two pointers can be applied on some subsequences problems. prefix sums and sliding windows represent subarrays/substrings, they are not applicable here.Typically, subsequence problems are more difficult, dynamic programming is used to solve a lot of subsequence problems.

## Subsets

In subsequences, the order matters but in subsets it does not.  
Note: subsets that contain the same elements are considered the same, so \[1, 2, 4\] is the same subset as \[4, 1, 2\].  
We will see subsets being used in the backtracking chapter.  
If a problem involves subsequences, but the order of the subsequence doesn't actually matter (let's say it wants the sum of subsequences), then you can treat it the same as a subset. A useful thing that you can do when dealing with subsets that you can't do with subsequences is that you can sort the input, since the order doesn't matter. So, generally the subset problems are easier than subsequences.

# Hashing

In an interview, it is expected that you know how to use the built-in data structures, but you wouldn't be asked to implement them yourself

A hash function is a function that takes an input and deterministically converts it to an integer that is less than a fixed size set by the programmer. Inputs are called keys and the same input will always be converted to the same integer

# What is the point of a hash function?

We know that arrays have O(1) random access. Given an arbitrary index, we can access and update its value in the array in constant time. The main constraint with arrays is that they are a fixed size, and the indices have to be integers. Because hash functions can convert any input into an integer, we can effectively remove the constraint of indices needing to be integers. When a hash function is combined with an array, it creates a hash map, also known as a hash table or dictionary.

With arrays, we map indices to values. With hash maps, we map keys to values, and a key can be almost anything. Typically, the only constraint on a hash map's key is that it has to be immutable (this is language dependent but generally a good rule of thumb). Values can be anything.

A hash map is an unordered(insertion order not remembered/preserved) data structure that stores key-value pairs. A hash map can add and remove elements in O(1), as well as update values associated with a key and check if a key exists, also in O(1). You can iterate over both the keys and values of a hash map, but the iteration won't necessarily follow any order (there are many implementations and this is language dependent for the built-in types).

Hash maps are also just easier/cleaner to work with. Even if your keys are integers and you could get away with using an array, if you don't know what the max size of your key is, then you don't know how large you should size your array. With hash maps, you don't need to worry about that, since the key will be converted to a new integer within the size limit anyways.

The biggest disadvantage of hash maps is that for smaller input sizes, they can be slower due to overhead. Because big O ignores constants, the O(1) time complexity can sometimes be deceiving \- it's usually something more like O(10) because every key needs to go through the hash function, and there can also be collisions(different keys convert to the same integer).

Hash tables can also take up more space. Dynamic arrays are actually fixed-size arrays that resize themselves when they go beyond their capacity. Hash tables are also implemented using a fixed size array \- remember that the size is a limit set by the programmer. The problem is, resizing a hash table is much more expensive because every existing key needs to be re-hashed, and also a hash table may use an array that is significantly larger than the number of elements stored, resulting in a huge waste of space.  
The point is, when you don't know how many elements you need to store, arrays are more flexible with resizing and not wasting space.

Note: remember that time complexity functions only involve the variables you define. When we say that hash map operations are O(1), the variable we are concerned with is usually O(n), which is the size of the hash map. However, this may be misleading. For example, hashing a string requires O(m) time, where m is the length of the string. The constant time operations are only constant relative to the size of the map.

# Collisions Resolution

When different keys convert to the same integer, it is called a collision. Without handling collisions, older keys will get overridden and data will be lost.  
When using chaining, we store linked lists inside the hash map's array instead of the elements themselves. The linked list nodes store both the key and the value.

Collisions are problematic because handling them is necessary, and handling them takes time, slowing down the overall speed and efficiency of the hash map. How can we design our hash map to minimize collisions? The most important thing is that the size of your hash table's array and modulus is a prime number. Prime numbers near significant magnitudes that are common to use are:

10,007  
1,000,003  
1,000,000,007

[https://stackoverflow.com/questions/1145217/why-should-hash-functions-use-a-prime-number-modulus](https://stackoverflow.com/questions/1145217/why-should-hash-functions-use-a-prime-number-modulus)

# Sets

An important thing to note about sets is that they don't track frequency. If you have a set and add the same element 100 times, the first operation adds it and the next 99 do nothing.

# Arrays as keys?

We said that being immutable is usually a requirement for being a hash map key. Arrays are mutable, so how do we store an ordered collection of elements as a key? Depending on the language you're using, there are several ways to convert an array into a unique immutable key. In Python, tuples are immutable, so it's as easy as doing tuple(arr). Another trick is to convert the array into a string, delimited by some character that is guaranteed to not show up in any element. For example, use a comma to separate integers. \[1, 51, 163\] \--\> "1,51,163".

# 

# Interface guide

**Map\<Integer, Integer\> hashMap \= new HashMap\<\>() {{**  
    **put(1, 2);**  
    **put(5, 3);**  
    **put(7, 2);**  
**}};**

**hashMap.containsKey(1); // true**  
**hashMap.containsKey(9); // false**

**hashMap.get(5); // 3**

**// If the key already exists, the value will be updated**  
**hashMap.put(5, 6);**

**// If the key doesn't exist yet, the key value pair will be inserted**  
**hashMap.put(9, 15);**

**hashMap.remove(9);**

**hashMap.size(); // 3**

**for (int key: hashMap.keySet()) {**  
    **System.out.println(key);**  
**}**  
**for (int val: hashMap.values()) {**  
    **System.out.println(val);**  
**}**

# Common application of hash table:

## Checking for existence

Anytime you find your algorithm running **if ... in ...**, then consider using a hash map or set to store elements to have these operations run in O(1). 

## Counting(tracking the frequency)

**Q:** [https://leetcode.com/problems/subarray-sum-equals-k/](https://leetcode.com/problems/subarray-sum-equals-k/)  
[https://leetcode.com/problems/group-anagrams/](https://leetcode.com/problems/group-anagrams/)  
[https://leetcode.com/problems/max-sum-of-a-pair-with-equal-sum-of-digits/](https://leetcode.com/problems/max-sum-of-a-pair-with-equal-sum-of-digits/)

So the common use cases of hashmaps are existence, counting, grouping, etc.

If we know that the charset is rather small, we can mimic what a HashSet/HashMap does with a boolean/integer array as a direct access table. Though the time complexity of query or insertion is still O(1), the constant factor is smaller in an array than in a HashMap/HashSet. Thus, we can achieve a shorter runtime by the replacement here.  
Commonly used tables are:  
int\[26\] for Letters 'a' \- 'z' or 'A' \- 'Z'  
int\[128\] for ASCII  
int\[256\] for Extended ASCII

# Linked list

- **LinkedList in Java is a doubly linked list alongwith stored pointers to first and last node.**

Usually, we will want to keep a reference to the head. This is because the head is the only node from which you can reach all elements in the linked list (you might have noticed that we can't go backward), so by keeping a reference to it, you ensure that you never "lose" any elements.

Linked lists have the advantage of not having fixed sizes. While dynamic arrays can be resized, under the hood they still are allocated a fixed size \- it's just that when this size is exceeded, the array is resized, which is expensive. Linked lists don't suffer from this. However, linked lists have more overhead than arrays \- every element needs to have extra storage for the pointers. If you are only storing small items like booleans or characters, then you may be more than doubling the space needed

When we have a reference to the node at i \- 1, then insertion and deletion is O(1). However, without that reference, you need to obtain the reference by iterating from the head, which for an arbitrary position is O(n).  However, this is still much better than a normal (dynamic) array, which requires O(n) for adding and removing from an *arbitrary* position.

The main disadvantage of a linked list is that there is no random access. If you have a large linked list and want to access the 150,000th element, then there usually isn't a better way than to start at the head and iterate 150,000 times. So while an array has O(1) indexing, a linked list could require O(n) to access an element at a given position.

# Linked lists with sentinel(guard/watcher) nodes

We call the start of a linked list the **head** and the end of a linked list the **tail**.  
The idea is that, even when there are no nodes in a linked list, you still keep pointers to a head and tail. The real head of the linked list is **head.next** and the real tail is **tail.prev**. The sentinel nodes themselves are **not part of our linked list.**  
Sentinel nodes sit at the start and end of linked lists and are used to make operations and the code needed to execute those operations cleaner. For example, while deleting the last node, nextNode will be null, and trying to access nextNode.next would not result in an error with sentinel nodes, because the last node's next points to the sentinel tail.

The sentinel nodes also allow us to easily add and remove from the front or back of the linked list. With the sentinel tail node, we can perform operations at the end of the list in O(1).

# Dummy pointers

Using the dummy pointer allows us to traverse the linked list without losing a reference to the head.

**int getSum(ListNode head) {**  
    **int ans \= 0;**  
    **ListNode dummy \= head;**  
    **while (dummy \!= null) {**  
        **ans \+= dummy.val;**  
        **dummy \= dummy.next;**  
    **}**

    **// we still have a pointer at the head**  
    **return ans;**  
**}**

Eg: doubly linked list operation

**ListNode head \= new ListNode(-1);**  
**ListNode tail \= new ListNode(-1);**  
**head.next \= tail;**  
**tail.prev \= head;**

**class ListNode {**  
    **int val;**  
    **ListNode next;**  
    **ListNode prev;**  
    **ListNode (int val) {**  
        **this.val \= val;**  
    **}**  
**}**

**void addToEnd(ListNode nodeToAdd) {**  
    **nodeToAdd.next \= tail;**  
    **nodeToAdd.prev \= tail.prev;**  
    **tail.prev.next \= nodeToAdd;**  
    **tail.prev \= nodeToAdd;**  
**}**

**void removeFromEnd() {**  
    **if (head.next \== tail) {**  
        **return;**  
    **}**

    **ListNode nodeToRemove \= tail.prev;**  
    **nodeToRemove.prev.next \= tail;**  
    **tail.prev \= nodeToRemove.prev;**  
**}**

**void addToStart(ListNode nodeToAdd) {**  
    **nodeToAdd.prev \= head;**  
    **nodeToAdd.next \= head.next;**  
    **head.next.prev \= nodeToAdd;**  
    **head.next \= nodeToAdd;**  
**}**

**void removeFromStart() {**  
    **if (head.next \== tail) {**  
        **return;**  
    **}**

    **ListNode nodeToRemove \= head.next;**  
    **nodeToRemove.next.prev \= head;**  
    **head.next \= nodeToRemove.next;**  
**}**

A large part of linked lists is moving pointers around. When it comes to linked list problems, many solutions are difficult to reach because of their elegance. In many cases, you could simply iterate through the linked list and put all the elements in an array, then just solve the problem using the array. However, this defeats the point of the problem and will almost guarantee you fail the interview. The point of these problems is usually to manipulate pointers in a clean way using O(1) space.

# Fast and slow pointers

# Reversing a linked list

While reversing a linked list is a common interview problem in itself, it is also a technique that can be a step in solving different problems.  
Solutions to linked list problems are usually simple and elegant \- to get to them, break down what you need to do and how you can do it, step by step.  
Most linked list problems don't have tricks, you just need a strong understanding of how to move pointers around.  
In an interview setting, be vocal about your thought process and your interviewer should help you fill any gaps. Having an example test case like 1 \-\> 2 \-\> 3 \-\> 4 in front of you while you work through the logic will be extremely helpful.  
**Q.**  
[2130\. Maximum Twin Sum of a Linked List](https://leetcode.com/problems/maximum-twin-sum-of-a-linked-list/)

# Stacks

The characteristic that makes something a "stack" is that you can only add and remove elements from the same end. It doesn't matter how you implement it, a "stack" is just an abstract interface.   
If you use a dynamic array, which is the most common and easiest way, then the time complexity of your operations is the same as that of a dynamic array. O(1) push, pop, and random access, and O(n) search. Sometimes, a stack may be implemented with a linked list with a tail pointer.

Stacks and recursion are very similar. This is because recursion is actually done using a stack. Function calls are pushed on a stack. The call at the top of the stack at any given moment is the "active" call. On a return statement or the end of the function being reached, the current call is popped off the stack

For algorithm problems, **a stack is a good option whenever you can recognize the LIFO pattern**. Usually, there will be some component of the problem that involves elements in the input interacting with each other. Interacting could mean matching elements together, querying some property such as "how far is the next largest element", evaluating a mathematical equation given as a string, just comparing elements against each other, or any other abstract interaction. Sometimes, the LIFO property is hard to see.

### 

### Interface guide

**// Declaration: Java supports multiple implementations, but we will be using**  
**// the Stack interface with the Stack implementation. Specify the data type**  
**Stack\<Integer\> stack \= new Stack\<\>();**

**// Pushing elements:**  
**stack.push(1);**  
**stack.push(2);**  
**stack.push(3);**

**// Popping elements:**  
**stack.pop(); // 3**  
**stack.pop(); // 2**

**// Check if empty**  
**stack.empty(); // false**

**// Check element at top**  
**stack.peek(); // 1**

**// Get size**  
**stack.size(); // 1**

### **Prioritize use of Deque over Stack**

The Stack class in Java is a legacy class and inherits from [**Vector in Java**](https://www.geeksforgeeks.org/java-util-vector-class-java/). It is a thread-safe class and hence involves overhead when we do not need thread safety. It is recommended to use [**ArrayDeque**](https://www.geeksforgeeks.org/arraydeque-in-java/) for stack implementation as it is more efficient in a single-threaded environment.

 **Deque\<Character\> stack \= new ArrayDeque\<Character\>();**  
        **stack.push('A');**  
        **stack.push('B');**  
        **System.out.println(stack.peek());**  
        **System.out.println(stack.pop());**

One more reason to use Deque over Stack is Deque has the ability to use streams convert to list with keeping LIFO concept applied while Stack does not.

**Stack\<Integer\> stack \= new Stack\<\>();**  
**Deque\<Integer\> deque \= new ArrayDeque\<\>();**  
        **stack.push(1);//1 is the top**  
        **stack.push(2);//2 is the top**
        **deque.push(1);//1 is the top**  
        **deque.push(2);//2 is the top**

**List\<Integer\> list1 \= stack.stream().collect(Collectors.toList());//\[1,2\]**  
**List\<Integer\> list2 \= deque.stream().collect(Collectors.toList());//\[2,1\]**

# String problems

Normally, string questions that can utilize a stack will involve iterating over the string and putting characters into the stack, and comparing the top of the stack with the current character at each iteration. Stacks are useful for string matching because it saves a "history" of the previous characters.  
**TIP:** Whenever we have to add/remove char(s) from a string consider using StringBuilder/Buffer as Stack if that fits in the case.

Q. [844\. Backspace String Compare](https://leetcode.com/problems/backspace-string-compare/)

# Queues

In a stack, elements are added and removed from the same side. In a queue, elements are added and removed from opposite sides. Like with a stack, there are multiple ways to implement a queue, but the important thing that defines it is the abstract interface of adding and removing from opposite sides.  
Adding to a queue is called **enqueue** and deletions are called **dequeue**. We want to implement a queue in such a way that these operations are O(1). A doubly linked list that maintains pointers to the head and tail (both ends, usually with sentinel nodes) can implement an efficient queue.  
There is also a data structure called a **deque**, short for double-ended queue, and pronounced "deck". In a deque, you can add or delete elements from both ends. A normal queue designates adding to one end and deleting to another end.

For algorithm problems, queues are less common than stacks, and the problems are generally more difficult. A queue is mostly used to implement BFS, outside of BFS, unlike stack, there aren't many problems whose main focus is a queue.

### Interface guide

**// Declaration: Java supports multiple implementations, but we will using**  
**// the Queue interface with the LinkedList implementation. Specify the data type**  
**Queue\<Integer\> queue \= new LinkedList\<\>();**

**// If you want to initialize it with some initial values:**  
**Queue\<Integer\> queue \= new LinkedList\<\>(Arrays.asList(1, 2, 3));**

**// Enqueueing/adding elements:**  
**queue.offer(4);**  
**queue.offer(5);**

**// Dequeuing/removing elements:**  
**queue.poll(); // 1**  
**queue.poll(); // 2**

**// Check if empty**  
**queue.isEmpty(); // false**

**// Check element at front of queue (next element to be removed)**  
**queue.peek(); // 3**

**// Get size**  
**queue.size(); // 3**

- We can use Deque (doubly ended queue) if want to insert/delete from both ends, LinkedList implements **Deque** interface<br>
**Deque\<Integer\> queue \= new LinkedList\<\>(Arrays.asList(1, 2, 3));** <br>
<img width="510" height="160" alt="image" src="https://github.com/user-attachments/assets/f4f3bbfe-610d-433f-b6a4-0219b22c01fc" /><br>
<img width="747" height="182" alt="image" src="https://github.com/user-attachments/assets/7e697e42-0571-4fb9-a4ea-57cab5411612" /><br>
- Deque extends Queue interface so it also have **offer** and **poll** methods
- Deque also have **push** and **pop** methods to behave like stack, **peek()** works the same always whether we use it as stack or queue, it always gets the element from the beginning of the Deque.<br>
<img width="392" height="97" alt="image" src="https://github.com/user-attachments/assets/3336d8a3-b754-4109-959c-1a71c93bb635" /><br>
- We can also use **ArrayDeque** instead of LinkedList for Deque. ArrayDeque is internally array(Circular array) and LinkedList is internally doubly linked list.

# Monotonic

Monotonic: *(of a function or quantity) varying in such a way that it either never decreases or never increases*.

A monotonic stack or queue is one whose elements are always sorted. It can be sorted either ascending or descending, depending on the algorithm. Monotonic stacks and queues maintain their sorted property by removing elements that would violate the property before adding new elements. 

Monctonic stacks and queues are useful in problems that, for each element, involves finding the "next" element based on some criteria, for example, the next greater element. They're also good when you have a dynamic window of elements and you want to maintain knowledge of the maximum or minimum element as the window changes. In more advanced problems sometimes a monotonic stack or queue is only one part of the algorithm.

[Daily Temperatures \- LeetCode](https://leetcode.com/problems/daily-temperatures/)

Here's some pseudocode for maintaining a monotonic increasing stack over an input array:

Given an integer array nums

stack \= \[\]

for num in nums:

    while stack.length \> 0 AND stack.top \>= num:

        stack.pop()

    // Between the above and below lines, do some logic depending on the problem

    stack.push(num)

# Trees & Graphs

## Nodes and graphs
A node is an abstract data type with two things. First, a node stores data. This data can be whatever you want - an integer, a boolean, a hash map, your own custom objects, or all of the above. Second, a node stores pointers to other nodes.

A graph is any collection of nodes and their pointers to other nodes. In fact, linked lists and trees are both types of graphs.

## Tree
Like a linked list, there are multiple types of trees. In this course, we will be focusing on binary trees. 
The start of a linked list was called the head. The start of a binary tree is called the root.

In a tree, a node cannot have more than one parent. (This is the main difference between a tree and **DAG**(Directed Acyclic Graph), DAG can have more than 1 parent)i.e., in a tree there is **exactly** one path between any 2 nodes while DAG can have multiple paths. All trees are DAGs but vice versa is not true.
A binary tree is a collection of nodes. Every node has between 0 to 2 children, and every node except the root has exactly one parent.

Trees (not just binary trees) are implemented all around us in real life. Some examples:
- File systems
- A comment thread on an app like Reddit or Twitter
- A company's organization chart

In each of these examples, the respective root nodes and children would be:
- The root directory, and subfolders/files
- The original post/tweet, and the comments and replies
- The CEO, and direct reports

If we modeled the company as a tree, then each person is a node, and an edge exists from A to B if A manages B. In that case, the CEO would be the root because they are at the "top" of the company and are not managed by any other employee. Let's say the CEO has 6 direct reports - the people in the C-Suite (like CFO, COO, CTO). This means the CEO has 6 "children", which also means that this is not a binary tree. Each of the people in the C-Suite will have people reporting to them, like VPs, and those VPs will have directors reporting to them, and so on.

The important characteristics of the company that makes it a tree are that each person only has 1 manager (parent), and the entire tree is connected (if you start at anyone and continuously trace their managers, you will always end up at the CEO).

In most tree questions, the root of the tree will be given as the input, just like how in linked lists, the head was given as the input.
The depth of a node is how far it is from the root node. **The root has a depth of 0. Every child has a depth of parentsDepth + 1**

A subtree of a tree is a node and all its descendants. Trees are recursive - you can treat a subtree as if it was its own tree with the chosen node being the root.
This is the most fundamental idea for solving tree problems - you can take any given node and treat it as its own tree, which allows you to solve problems in a recursive manner.
![image](https://github.com/user-attachments/assets/cb564c84-6800-4a43-963a-17b232ae7db1)
Enclosed in the green box is the subtree rooted at the node with value 1. This can be c
alled the right subtree of the node with value 3 (the root). Notice that this subtree is a binary tree itself.

## Code representation
Just like with a linked list, binary trees are implemented using objects of a custom class. This is the typical class definition that will be provided to you in algorithm problems:

```
class TreeNode {
      int val;
      TreeNode left;
      TreeNode right;
      TreeNode (int val) {
          this.val = val;
      }
}
```
In binary tree problems, you will be given a reference to the root of a binary tree as the input. You can access the root's left subtree with root.left and the root's right subtree with root.right. Like with linked lists, each node will also carry a value val as data. In a linked list, the tail (last node) has its next pointer as null. In a binary tree, if a node does not have a left child, then node.left will be null, and vice-versa with the right child. Remember that if both children are null, then the node is a leaf.

## Binary trees
Traversing a binary tree follows the same idea as Linked List. We start at the root and traverse by using the child pointers .left and .right. When traversing linked lists, we usually do it iteratively. With binary trees, we usually do it recursively.

There are two main types of tree traversals. The first is called depth-first search (DFS). For binary trees specifically, there are 3 ways to perform DFS - preorder, inorder, and postorder (don't worry though, the type you choose rarely matters). The other main type of traversal is called breadth-first search (BFS).

## Depth-first search (DFS)

In a DFS, we prioritize depth by traversing as far down the tree as possible in one direction (until reaching a leaf node) before considering the other direction.
Trees are named as such because they resemble real-life trees. You can think of the paths of a binary tree as branches growing from the root. DFS chooses a branch and goes as far down as possible. Once it fully explores the branch, it backtracks until it finds another unexplored branch.
Because we need to backtrack up the tree after reaching the end of a branch, DFS is typically implemented using recursion, although it is also sometimes done iteratively using a stack.

```
public void dfs(Node node) {
    if (node == null) {
        return;
    }

    dfs(node.left);
    dfs(node.right);
    return;
}
```
It goes as follows:

1. Handle the base case(s). Usually, an empty tree (node = null) is a base case.
2. Do some logic for the current node
3. Recursively call on the current node's children
4. Return the answer

Steps 2 and 3 may happen in different orders.

The most important thing to understand when it comes to solving binary tree problems is that **each function call solves and returns the answer to the original problem as if the subtree rooted at the current node was the input**

### Preorder traversal
In preorder traversal, logic is done on the current node before moving to the children.

```
public void preorderDfs(Node node) {
    if (node == null) {
        return;
    }

    System.out.println(node.val);
    preorderDfs(node.left);
    preorderDfs(node.right);
    return;
}
```

### Inorder traversal
For inorder traversal, we first recursively call the left child, then perform logic (print in this case) on the current node, and then recursively call the right child.
This means no logic will be done until we reach a node without a left child since calling on the left child takes priority over performing logic.

```
public void inorderDfs(Node node) {
    if (node == null) {
        return;
    }

    inorderDfs(node.left);
    System.out.println(node.val);
    inorderDfs(node.right);
    return;
}
```
**Iterative inorder**
```
public void iterativeInorder(TreeNode root) {
        Stack<TreeNode> stack = new Stack<>();
        TreeNode curr = root;
        while (!stack.isEmpty() || curr != null) {
            if (curr != null) {
                // go left most
                stack.push(curr);
                curr = curr.left;
            } else {
                curr = stack.pop();
                System.out.println(curr.val);
                curr = curr.right;
            }
        }
    }
```
Notice that for any given node, its value is not printed until all values in the left subtree are printed.

### Postorder traversal

In postorder traversal, we recursively call on the children first and then perform logic on the current node. This means no logic will be done until we reach a leaf node since calling on the children takes priority over performing logic. In a postorder traversal, the root is the last node where logic is done.

```
public void postorderDfs(Node node) {
    if (node == null) {
        return;
    }

    postorderDfs(node.left);
    postorderDfs(node.right);
    System.out.println(node.val);
    return;
}
```

Notice that for any given node, no values in its right subtree are printed until all values in its left subtree are printed, and its own value is not printed until after that.

The name of each traversal is describing when the current node's logic is performed.

  Pre -> before children
  
  In -> in the middle of children
  
  Post -> after children


In many problems, the type of DFS used doesn't even matter, it's just important that all nodes are visited. Knowing the differences between the three types of DFS is mostly good for trivia.

To solve binary tree problems, you must think recursively. When thinking about designing recursive functions, a good starting point is always the base case.

https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/<br>
https://leetcode.com/problems/maximum-difference-between-node-and-ancestor/description/

#### Binary Tree DFS Iterative Code Fromat
All three types of DFS can be implemented iteratively, but postorder and inorder are more complicated to implement than preorder (which is very easy). For most problems, the type of DFS doesn't matter.
We make use of a stack and use a while loop until the stack is empty. In each iteration of the while loop, we handle a single node - this is equivalent to a given function call in the recursive implementation. All the logic that is done in the function should be done in the while loop, including handling the children, which is done by pushing to the stack.

**To start, think what data to put in stack, generally a entry in stack should have all the info that a stack would have when using recursion approach, that's what Pair class represent in below example.**

Code format for implementing a DFS iteratively (here preorder):
```
/**
 * Problem: Find Maximum Depth of Binary Tree
 *
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
// We don't have the return values like recursion to store the depths,
// so we will instead need to associate the current depth with each node on the stack.
// We can use 2 stacks also instead of creating a Pair object.
class Pair {
    TreeNode node;
    int depth;
    Pair(TreeNode node, int depth) {
        this.node = node;
        this.depth = depth;
    }
}

class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        
        Stack<Pair> stack = new Stack<>();
        stack.push(new Pair(root, 1));
        int ans = 0;
        
        while (!stack.empty()) {
            Pair pair = stack.pop();
            TreeNode node = pair.node;
            int depth = pair.depth;
            
            ans = Math.max(ans, depth);
            if (node.left != null) {
                stack.push(new Pair(node.left, depth + 1));
            }
            if (node.right != null) {
                stack.push(new Pair(node.right, depth + 1));
            }
        }

        return ans;
    }
}
```
**NOTE:** In the code, we are adding node.left before node.right. But we visiting right before left as popping from a stack removes the most recently added element, thus when working iteratively, the visit order is opposite the insertion order.


## Binary trees - BFS
A **"full"** binary tree (sometimes referred to as a proper, plane, or strict binary tree) is a tree in which every node has either 0 or 2 children.<br>
A **"complete"** binary tree is one where every level (except possibly the last) is full, and all the nodes in the last level are as left as possible. A complete binary tree can be efficiently represented using an array.<br>
A **"perfect"** binary tree is in which all interior nodes have two children and all leaves have the same depth/level. A perfect binary tree is a **full** binary tree. A perfect tree is always **complete** but a complete tree is not always perfect.<br><br>
In BFS, we traverse all nodes at a given depth before moving on to the next depth.<br>
If we performed **DFS** on a large tree, the **depth** of the nodes you would traverse may look something **like 0, 1, 2, 3, 4, 5, 6, ....**<br>
If we performed **BFS** on a large complete binary tree, the **depth** of the nodes you would traverse would look **like 0, 1, 1, 2, 2, 2, 2, 3, 3, ....**<br><br>
While DFS was implemented using a stack (recursion uses a stack under the hood), BFS is implemented **iteratively with a queue.** You can implement BFS with recursion, but it wouldn't make sense as it's a lot more difficult without any benefit.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b385d77e-6028-4506-88ea-04fe8c4d55bd" />


### When to use BFS vs DFS?
Mostly, it doesn't matter what we use, because every "visit" to a node will store sufficient information irrespective of visit order.
However, implementing DFS is usually quicker because it requires less code, and is easier to implement if using recursion, so for problems where BFS/DFS doesn't matter, most people end up using DFS.
On the flip side, there are quite a few problems where using **BFS makes way more sense** algorithmically than using DFS. Usually, this applies to any problem where we want **to handle/analyse the nodes according to their level**.

In an interview, you may be asked some trivia regarding BFS vs DFS, such as their drawbacks. The main disadvantage of DFS is that you could end up wasting a lot of time looking for a value. Let's say that you had a huge tree, and you were looking for a value that is stored in the root's right child. If you do DFS prioritizing left before right, then you will search the entire left subtree, which could be hundreds of thousands if not millions of operations. Meanwhile, the node is literally one operation away from the root. The main disadvantage of BFS is that if the node you're searching for is near the bottom, then you will waste a lot of time searching through all the levels to reach the bottom.

In terms of space complexity, DFS uses space linear with the height of the tree (the maximum depth), whereas BFS uses space linear with the level that has the most nodes. In some cases, DFS will use less space, in other cases, BFS will use less.

For example, in a perfect binary tree, DFS would use 
O(log n) space, whereas BFS would use O(n). The final level in a perfect binary tree has n/2 nodes, but the tree only has a depth of log n.However, if you have a lopsided tree (like a straight line), then BFS will have an O(1) space complexity while DFS will have O(n) (although, a lopsided tree is an edge case whereas a more full tree is the expectation).

### BFS code implementations
```
public void printAllNodes(TreeNode root) {
    Queue<TreeNode> queue = new LinkedList<>();
    queue.add(root);

    while (!queue.isEmpty()) {
        int nodesInCurrentLevel = queue.size();
        // do some logic here for the current level

        for (int i = 0; i < nodesInCurrentLevel; i++) {
            TreeNode node = queue.remove();

            // do some logic here on the current node
            System.out.println(node.val);

            // put the next level onto the queue
            if (node.left != null) {
                queue.add(node.left);
            }
            if (node.right != null) {
                queue.add(node.right);
            }
        }
    }
}
```
We store the number of nodes in the current level **nodesInCurrentLevel** before iterating to **make sure the for loop doesn't iterate over any other nodes**.<br>
With an efficient queue, the dequeue and enqueue operations are O(1), which means that the time complexity of BFS is the same as DFS. Again, the main idea is that we visit each node only once, so the time complexity is O(n⋅k) where n is the total number of nodes, and k is the amount of work we do at each node, usually O(1).

## Binary Search Trees
In BST, for each node, all values in its left subtree are less than the value in the node, and all values in its right subtree are greater than the value in the node.<br>
This property also implies that values in a BST must be unique.<br>
With a binary search tree, operations like searching, adding, and removing can be done in O(logn) time on average, where n is the number of nodes in the tree, using **binary search**.<br>
A tree that had no right children and was just a straight line (basically a linked list), the time complexity would be O(n).

_**Trivia to know: an inorder DFS traversal prioritizing left before right on a BST will handle the nodes in sorted order.**_
https://leetcode.com/problems/minimum-absolute-difference-in-bst/description/
https://leetcode.com/problems/validate-binary-search-tree/

# Graphs
A graph is any collection of nodes(Vertices) and connections between those nodes(Edges).
A binary tree is a graph, it just has a lot of restrictions on it. The most prominent ones are that every node has at most one parent and at most two children. When we lift the restrictions, graphs can take many more forms. Graphs are part of our everyday lives. We can model literally anything as a graph. Some examples of practical applications would be social networks like Facebook, Twitter, Instagram, and TikTok, the roads in cities, circuit boards, internet network traffic, crypto blockchains, models in biology, and so much more.

## Graph terminology
**directed** - can only traverse in one direction.
**undirected** - can traverse in both directions

_In binary trees, the edges were directed. Binary trees are directed graphs. You can't access a node's parent, only its children._ 

**connected component** - A connected component of a graph is a group of nodes that are connected by edges.

_In binary trees, there must only be one connected component (all nodes are reachable from the root)._

**indegree** - The number of edges that can be used to reach the node.
**outdegree** - The number of edges that can be used to leave the node.
**neighbors** - Nodes that are connected by an edge.

_In binary trees, all nodes except the root had an indegree of 1 (due to their parent). All nodes have an outdegree of 0, 1, or 2. An outdegree of 0 means that it is a leaf. Specific to trees, we used the parent/child terms instead of "neighbors"._

**Cyclic** means that the graph has a cycle, **acyclic** means that it doesn't. Cycle means when you have a path in the edges that leads to visiting the same nodes infinitely.

_Binary trees by definition cannot have a cycle._

## How are graphs given in algorithm problems?

In linked list problems, the **head** of the linked list is given. In binary tree problems, the **root** of the tree is given. In graph problems, only information about a graph is given. There are multiple common formats that this information can come in. We will take a look at a few.


> An important thing to understand is that with linked lists and binary trees, you are literally given objects in memory that contain data and pointers. With graphs, the graph doesn't literally exist in memory.

In fact, only the "idea" of the graph exists. The input will give you some information about it, and it's up to you to figure out how to represent and traverse the graph with code.

Many times, the nodes of a graph will be labeled from 0 to n - 1. The problem statement may or may not explicitly state the input is a graph. Sometimes there might be a story, and you need to determine that the input is a graph. For example, "there are n cities labeled from 0 to n - 1". You can treat each city as a node and each city has a unique label.

With binary trees, we had left or right as neighbours, but with graphs, we can have any neighbours. So, before we start our traversal with the graph, we usually need to do some work to make sure that for any given node, we can immediately access all the neighbors of said node.

#### First input format: array of edges

<img width="1534" height="855" alt="image" src="https://github.com/user-attachments/assets/7658641f-40f3-4845-80b0-3ddfed20b922" />
This example graph can be represented by an array of directed edges: edges = [[0, 1], [1, 2], [2, 0], [2, 3]]
Notice that the graph in the image does not exist in memory. It exists only as an idea derived from the array [[0, 1], [1, 2], [2, 0], [2, 3]].

The problem may have a story for these edges - using the cities example, the story would be something like "[x, y] means there is a highway connecting city x and city y". The edges could be directed or undirected. This information will be in the problem description.
So, why can't we immediately start traversal? **At every node, we would need to iterate over the entire input to find the neighbors**

 We want a data structure where we can give a node as an argument and return a list of neighbors. The easiest way to accomplish this is using a hash map.
 After building this hash map, we can do graph[0] and immediately have all the neighbors of node 0.

> A good analogy for this: imagine you're on Facebook and you want to see a list of all your friends. However, the Facebook engineers decided to keep their graph in the form of an array of edges! You would need to look at every single connection in the world (which is likely in the hundreds of billions if not trillions) and find the connections that involve you. However, if the graph is built beforehand, you can easily just click the friends tab on your profile to see only your friends.

```
public Map<Integer, List<Integer>> buildGraph(int[][] edges) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    for (int[] edge: edges) {
        int x = edge[0], y = edge[1];
        if (!graph.containsKey(x)) {
            graph.put(x, new ArrayList<>());
        }
        graph.get(x).add(y);

        // if (!graph.containsKey(y)) {
        //     graph.put(y, new ArrayList<>());
        // }
        // graph.get(y).add(x);

        // uncomment the above lines if the graph is undirected
    }

    return graph;
}
```

#### Second input format: adjacency list
<img width="1534" height="855" alt="image" src="https://github.com/user-attachments/assets/7658641f-40f3-4845-80b0-3ddfed20b922" />
The graph in the image above can be represented by the adjacency list graph = [[1], [2], [0, 3], []].
graph[i] will be a list of all the outgoing edges from the i<sup>th</sup> node.
with this input, we can already access all the neighbors of any given node. We don't need to do any pre-processing! This makes an adjacency list the most convenient format.

#### Third input format: adjacency matrix
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dd5373e2-f991-4663-86d5-b71fc7841f10" />

Given a 2D matrix of size n x n, if graph[i][j] == 1, that means there is an outgoing edge from node i to node j.

When given this format, you have two options:
- During the traversal, at any given node you can iterate over graph[node], and if graph[node][i] == 1, then you know that node i is a neighbor.
- Alternatively, you can pre-process the graph, build a hash map, If graph[i][j] == 1, then put j in the list associated with graph[i]. This way, when performing the traversal, you will not need to iterate n times at every node to find the neighbors. This is especially useful when nodes have only a few neighbors and n is large.
> For a sparse graph adjacency list is better, for a dense graph adajacency matrix is better.

Both of these approaches will have a time complexity of O(n<sup>2</sup>)

#### Last input format: matrix
The last format we'll talk about is more subtle but very common.
The input will be a 2D matrix and the problem will describe a story. Each square will represent something, and the squares will be connected in some way. For example, "Each square of the matrix is a village. Villages trade with their neighboring villages, which are the villages directly above, to the left, to the right, or below them."

In this case, each square (row, col) of the matrix is a node, and the neighbors are (row - 1, col), (row, col - 1), (row + 1, col), (row, col + 1) (if in bounds).

Unlike other input formats, the nodes in these graphs are not numbered 0 until n. Instead, each element in the matrix represents a node. The edges are determined by the problem description, not the input.


### Code differences between graphs and trees

-  A binary tree has a root node to start traversal from, a graph does not always have an obvious "start" point, this will depend on the problem and what you are trying to solve.
- When traversing a tree, we refer to node.left and node.right at each node. When traversing a graph, we will need to use a for loop to iterate over the neighbors of the current node, since a node could have any number of neighbors.
- To prevent cycles and unnecessarily visiting a node more than once, we should use a set **seen**. Adding and checking for existence in a set takes constant time; O(1).
> This wasn't necessary with trees because we started at the root and the edges only moved "down" - once we left a node, there was no way to get back to it.

> We can use an array for **seen** instead of a set, if the range of states is known (which it usually is, because most graph problems have the nodes numbered from 0 to n - 1).

> Unlike trees, in graphs, the nodes aren't exactly given to us. We are simply told that there exists some nodes numbered from 0 to n - 1, and we are given information regarding the edges. Thus, we treat the integers from [0, n - 1] as the nodes. This is why our dfs(node) function takes an integer as an argument. With trees, we passed the node object as an argument. Here, we pass the integer label of the node. This is a concept that you will need to master - with graphs, the graph only "exists" as an idea. It is up to you to implement a method of representing the nodes and edges and traversing over them.

> With Adjacency List, the time complexity for DFS on graphs is usually O(n+e), where n is the number of nodes and e is the number of edges. In the worst-case scenario where every node is connected with every other node, e=n<sup>2</sup>.
> With Adajacency Matrix, the time complexity for DFS on graphs is always O(n<sup>2</sup>).
> Space complexity = O(n), for the recursion call stack O(n) (in the worst case) as well as for **seen**/**visited**. If we build Adajacency list from given adjacency matrix then space complexity is O(n + e).

## Graphs - DFS
Implementation of DFS for graphs is similar to implementation for trees. Doing it recursively follows the same format: check for the base case, recursively call on all neighbors, do some logic to calculate the answer, and return the answer. You can also do it iteratively using a stack.
## Graphs - BFS
Like with trees, in most graph problems, it doesn't really matter if you use DFS or BFS, and there are rarely scenarios where DFS performs better than BFS - people just choose DFS because it's faster/cleaner to implement, especially recursively.

But, there are some problems where using BFS is clearly better than using DFS. In trees, this was the case when we were concerned with tree levels. In graphs, it is mostly the case when you are asked to find the **shortest path**.
BFS on a graph always visits nodes according to their distance from the starting point.

> The above statement was always the case on binary **trees**, even if you did a DFS, because there is **only one possible path** to any node from the root. In a graph, there could be many paths from a given starting point to any other node.

> We implemented DFS primarily with **recursion**, which uses a stack under the hood. To implement BFS, we will use a **queue** (**iteratively**) instead.
> The steps taken to implement BFS are very similar to DFS. At each node, do some logic, then iterate over the neighbors, check if the neighbor is in seen, and if it isn't, add it to **seen and the queue**. The main difference is that we are using a queue instead of a stack.

# COMPLEXITY OF SOME common METHODS IN JAVA

**str.toCharArray()** \= \> time: O(n), space: O(n)  
**str.charAt(i)** \=\> O(1)

## **new String(“a”) Time Complexity: O(n)**

It creates a char array and fills each character of the string in the array.

## **.length() Time Complexity: O(1)**

Because string holds a counter variable.

## **Concatenation — “a” \+ ”b” Time Complexity: O(mn)**

#### **Better Approach: StringBuilder**

Use StringBuilder with the .append() method, It creates an internal buffer that expands only on demand. Its time complexity is almost **O(m+n)**.

## **.contains() and .indexOf() Time Complexity: O(mn)**

.contains() calls .indexOf() method and returns true if index \> \-1.  
It is quite surprising that java uses a naive method (Loop inside loop) for finding a string in another. There are several algorithms out there that do the same job in O(n) like KMP, but for them there’s overhead space and time cost as well. So engineers at Sun/Oracle must have empirically tested various algorithms and decided that naive method works best on average for all kind of scenarios.

[https://dev.to/taosif7/optimise-your-string-algorithms-in-java-17ef\#:\~:text=substring()-,Time%20Complexity%3A%20O(n),original%20string%20to%20new%20one](https://dev.to/taosif7/optimise-your-string-algorithms-in-java-17ef#:~:text=substring\(\)-,Time%20Complexity%3A%20O\(n\),original%20string%20to%20new%20one).

**`substring`**`()` is an O(n) operation from java 7 before java 7 it was O(1).  
**`deleteCharAt`**`()` in `StringBuffer` and `StringBuilder` is a linear-time operation(space and time both are O(n))

[image1]: <data:image/png;base64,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>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAUsAAAA2CAIAAADBHixiAAAVvklEQVR4Xu2deZxO1R/Hb0RSfslLJNnJWKbGkoSZxk62hpSM7MtgZMgyGDOGhkH2JSHG2EJJZS1biShLZInIHqHGNiTx/D6eb89xnu957p07PM/YzvuP53Xv95y7PPee7/d8v2e7hkOj0dy/GFyg0WjuI7SGazT3M1rDNZq7i1OnTnGRCRcvXvznn3+41B2t4RrNTa5cuZKizviUmTNnBgUF/fvvvzzBE0uWLClduvSlS5d4goTWcI3mP7Zs2ZI5c2bDMN5++22eliYsX768YMGCly9f5gnmJCQkBAYGcqmE1nCN5j+uX7+OChwaHhISwtPSBH9//8TERC5NibCwsIkTJ3KpC63hGo0b0PCGDRtyqe/p3bt39uzZudQGixcvxj2fO3eOJzjRGq7RuHGnNBzX7dq1K5faw8/Pr0OHDlzqRGu4RuOGVzT84sWLXGTJxo0bcd2kpCSeYI/+/fvjcC514lmq0TyweNTwRYsW9ejRY8CAAagqjx49ylKXLl3arl27uLg4eNrLly+vX78+TvLBBx+wbBb07dsXh3hsxp8zZ05kZGRERITD2VKAe4iOjv7ss8/kPH369MHhV69elYWE1nCNxg1Vw2vUqBEaGrpnz56TJ09C05Bh/PjxInXFihX58+dPTEy8fPlyuXLlkHr48OH4+Pj3339fOkcK4KjChQszIRS+atWqZFOKFy+Oq6Cunj9/fu7cuZFfbnL/7rvvIIHyS0f/h9ZwjcYNpuH16tV74oknpHTH2LFjkWfBggW0i+2mTZvS9r59+7Dbs2fPm7ntgaO6dOnChOHh4cJMjBgxAnm++uorbJcpU6Zo0aJuWZ1ngJfBhDfkXKDRPNjIGr57927sNmvWzD3LjTzPPPOM2EYNLye99dZbYtcmOKpjx46y5Pz587Vr1xa75MZL6Rwzy2J1jEbzACJr+JQpU7DbsmVL9yyOjBkzQn7hwgWHM3+DBg1IvmvXLuwicnbLbQNVwx1OL11sI4Ofn5+UyNEartHYwr6Go5rF9rBhw7A9YcKE5OTksmXLIkhmme2AM3Tq1IlLJZCBGtuA5xY1reEajR1kDbfjpdesWXPbtm0jR46Mioq6hRFpBE7YvHlzJvz7779pY/To0YYrCHc4+8Zmzpx5M58TZOjWrRsT3pBzwR3ljz/+4CITzp49e/36dS69fzl9+jQXKfz5559cdPfx119/2X9x9mdZeRHDPZBWW9pI30RLW/Xq1Q8dOiRn8MiZM2dQvM3+e2BgoOHe3bVq1SpIFi5c6HAOdzOkIPzll1/+5ZdfxC4YOnQoMqxevVoWEm4afmcn1sTHx7/22mtcagLcp+DgYC71GXgyNqf7+IIOHTq88847XKrQt2/fJk2acKk7qBbwX7g0rVi/fn3JkiXtWCuidevWwjVNA/BwYFOgKo899tiRI0fICXe4estQnyclJS1atMhw7y378MMPIcmZM2fnzp3btGkTHh4OhWSzR6CT/v7+MTExAQEBslxAKnrt2jUhiY2NNZzO/xdffPHSSy9hG2UeN1C+fHkIpUNvMGDAANkEyNyU4m8YTu5IUcbdly5dmkstiYuLs28RbpkLFy6gUOKx5MqVi6elCe+++679v9m+fXuLkY9UDsCGDRt4mu/Zv38/1ODw4cM8wZKQkJAhQ4ZwqW/YsmULPO0ePXpAS3v16vX555+LJCg2XgS0Dtor19h4kuXKlUOg3r1797Zt23bs2BGajCdcsGBBkefVV19FtU/bSDpx4oRIElCHtuyFobaHNw7nH4Ybu2vWrMFd4fY8NuOVKFGiQIECXOrETe9RUZhZAp8C5yR37tzffvstT0iJ+vXrf/nll1zqA4KCgtKlS8elvuf48eNwEdVBVBbA3u/atYtLXaxcuRKvePPmzTzB99StWxdqw6U2QL138uRJLr07wMNEHc6ENAQV8Qi2of9w40kOpUWF7JZVws/Pr127dlxqA7geuNyyZct4ghM3faaxb7IkbWjYsGGZMmW41Abjxo1LmxuuVq3aHdHwokWLpnauMqpxiylKP/30E57Y1q1beYKPmTt3ruHuhdoH3mWpUqW49O4Af2ratGlc6nCgtJw9e9bhzDBr1iye7AkYXzMf3hpUzM8++yyXunBTD5jYtFEYGVTgRioH8cpkyZJlxIgRXOptKleu/NBDD3Gpj/n111/xZOC/8QRLaIazmUWHI3pHNDxHjhwVK1bkUnscO3YM97xz506ecBewfPly3Bt8ycmTJyNIRvQOZ75q1apjxoyhDIZ72AtHdd++fWKX0bNnz2HDhnGpJYgicQkL18D7Gm69pozKvHnzbueir7/++u0cbhOvaDgNkLAPwrDHH3+cS22AILBIkSJc6sQrGp7aP3LmzBlc9Mcff+QJtkmfPn2tWrW49O4gOTm5W7duiMAHDhyIV4ZofP/+/SIVLjpc1AMHDkD/P/nkk+bNm1vElbAFCLImTZrEE0yAm1C+fPkZM2bwBImUNTwxMbF37964dQT66uy2mTNndurUCf8tOjp6yZIl1Ohv8R9UQkJC1IsSsIsIHCIjIx3OrqCYmJh+/fp98803ch6Lw72IRw2Hx9u9e/f33nsPL5XdFTh06FDr1q0HDx7ctWtX1Kg0YwH2iGWzAIrK+mlkUBri4+PxTKKioljgXaBAgaeeekqWCDxqONwE/JFBgwa1adNm27ZtchLYvn07/RH8hRUrViAPzmCnbV+wYMECHMI6eAicEO+3c+fO1MiEq+A2pkyZwrLB6X3xxReZ8F6hS5cuKMYDBgzAQ/bYzCYDpYUecakJX3/99UcffcSl7qSg4XisUGAU1oMHD7Zs2RKpcgPj9OnTn3vuucWLF0PzEQkgFRU43haqZekcVly+fBlHIcplclj9cuXK4X7g9mTNmhVROkwMTKDhRM5JAZ5FqIOig/s/fvz4MXOQijxigIGKquGwNRUqVFi7du358+fHjRsHVXzjjTdE6qlTp/BkkAd/sEePHrjDhISEH374oXHjxtI5rCAX3UyRRo0aVbp0aegD9BxnRk656xhqb5g0p6kaDo2tWbMm7g0vMS4uLmPGjHJr/J49e/Lnzz98+HA4/6GhoTh21apV8AnVIZYW4AzsrRFvvvlmo0aNUL/BTGfKlKlv376oTvCoDcUcUNn7/fffZaEMko4ePWr9lkFqW/LvA6w0/Pnnny9RooSUfsMaIcP333/vcMXPqMEoafXq1didOnWqnD9Frly5gqPUVabw4oWZaNeuHfJQ9JIzZ05mDshGWFx34cKF0LF+KYHwCXUyP9gF0/AJEybgoihPQkKTikS5DwoKypAhg0iFkwmFF7t2QBHHCdevX88THA64S0iCCaDdgIAAw320A43E2rRpk5AImIbTUAp5EAS9R6g67ebJk0fMaqSXpZrjFPnf//4He82EY8eODQsLo226KMwWtps1awYrw6wtqjVkgIrKQhkci//CX6oCjAg1cT84mGo4HABDUmCCWnHg+tOuXBRoNzY2VuzagU4omiUI+AtyDzDCGHFXKqhCDUsN9wpMw1EEVf+5YsWKuBPq2cIjeuSRR0QSghd51w579+7F2eAjMPm1a9cM97od5mbo0KFSlht+NfKgWpaFhKzh9OiYEQd58+Y1XNOPc+TIIU9UzJ07t1mEbwE0XB3sUKdOHTGEkbwz+Gu0qw78onEmskn1BbT8ONyiq/cmuHN1RJOphpN1ZxrucKqxyIMNCpIBQk3Dvc6BYUadj9hDSFQ8arjDGWTSBtx+ZJCn0THSXsPh6eGKTz/9tHuWG0XWcEUxrHfNcJ9giJKNoKNFixaobIWQYabhAwcONFJqYLep4fDFsK32U9IIH8qDCjxfvnwkp3dBAzBShUcNlwsiPAW1mUMmbTQ8V65cxr0P67O4LQ0n/xkGGLEuno6o2wUI8AoVKsSEMqThcNh4govTp08bUl+aOqiWegssNNzrcbgdDd+5cye227Zti3PCxhmuul1AvSwW45lJw9UGPIROhvnCmsSOHTsML2k43SfsOJ58kyZNsJ2cnMzypwg0XL2KzMMPPyzKpcc+c0T+hqWGeyUOf7DqcDteOqLNAwcOwFGHXZdb4ATZs2cfNGgQl0qguOCE6rBEoWydOnVCBtFWDJ1hw+tpILFFB4Mv4vAUvXTYx+nTp+PSqKvj4+PVUovHYt0TRjZCbVYtVqyYmNUkwPll87RhwwbDJIZPrZcORwP3gP+CP6K6WjbBP4XVYEJhrGmKhRjXOWPGDHU1ojlz5hiWBlHH4Wa4aTgb06a2tIWHhxuuljaHs0xb1HvUC4rShjwWj5XKkyzBOzZc3acIyEXq2bNny5Yty05FnTeo8WSh16levbocSKstbXv27DGkljbYlISEBJGqIoYomk2no3hbbZ8rVaoUMw2w2ePGjZOfAK0W5rGypTFtIjpQW9poWKtoXmnevDlsvUg1Ay8FptZsTguZ6YMHDwoJtg1X/TF//nxDGpINV0gdrgOPCVaVCTV2uKlaqOWpT2Lu3Lk04M7h7C3r3LkzKmpIJk+ebLj3lqHeo1KIV4jaFfofExPDUqtUqRIbGxsYGChm2zFQSxjuGt60aVNIEHrhivDusL106VLUjf7+/hDKOR3OHhd2uHeBpqHg0m2sW7dO2Jd+rt6ypKQkuBjZsmWTe8ug/IYTqDFsEJ4PHg6sAKVS+S5evDgsAp6bOjGYQL2XNWtWJjxx4gSOhcMMRx3WYdiwYbB6qJnlPEWKFPG4DgFMLakT7ke8Yrm3bOPGjXCY5d6yTZs2IT+EuFXkRGGIiIg45t6mjZtBjDZ06FBc1+N8T7Ia8jgQiqtxts2bN5Pvg9KCEhgSEoIN6dD/wA3AYeTS+xf4LBbD1Ag7neEOoeF493hD8GFQEFH/wLEUdj0xMRHeO402QbUsjly8ePELL7yAsoICgWKKDaqNxVeU8OLz5ctHVTHKopkezpo1iyWh7CLwGzlyJNmLefPmdevWDf4F9FzORmTJkgVGhEu9x+nTp2GhaFRGz5495WmDNOIFLiXkcpMY/myDBg1q166No6DhHTp0qFu3Lik8NRfjmRjSDMQ8efJ8+umn4nABDs+UKROXOhy//fZb+/btcVd4I6gG2SBCmoeA9ygLCTjbOATvC1oaFRUlglIa8YIT4tXLxgI6Wa1atUaNGqEA4I+EhYUFBwfj5OnSpRPD2vDqxQRPVLNqwwE4efKkofTeobwNHz4c/xGPa9++fTg5bsBjIEDmMlVLl94OKNiwZTA0qfp+mBeBFQ4ICBC2Ei4tDfdgXQyw0ah4Uhzu7VnrUoSaVcWiEwIavUTb2BC9OBQt38znDtzOW3t/KOuGFKXfJcBJrlevHhNSvz118qPWypw5s0iCHfTo4Fx1jjiw4yTLUNtYalfk9whqZtVSkLpSpAanT24UYIt4yzRu3Ni6sc2CiRMnWhQerzN69OhixYoZ7oOI0gw4jHBYxNgeaDUiJgTLuJ/o6Gj3vDd45ZVXrMfJ3eKDIw1fs2YNkyP2S58+vcPZ3WVI85DhiFq8pGnTplWtWpVLbVCrVq1bns/gO8qXL68uqQ8QzpCGwz9HcEHCbdu2ebSVBOJk1Cdcagnsxa1NQlSBq+9xYaAnn3wS/jw2Hn30UY9rg6kgMClQoEBq5ywQcA3UtlifQrGMWAEiLUH1oM4mhD9ruBZ+ZMDvtu6uMtW6FEEMgKvCNqPUwmHYu3cv7D2CpY8//hipCOqESpOL7tHHFoSGhs6ePZtLLYEPidNaNIDfKfB/UfSh5/CEUeMhtIE7Cp1v0aIFZcArodV5HM6YuX79+uJYlcqVK5M62YEqcIt2zVRBzYcwvojaaBEihCRwT8QYB4RI8pSv3bt3i1ZYlSlTpph9W8uCSZMmoc5Qx8D4FFQ5d0TD161bh+uqa+CwVZxkyDe0CNo9H2YTvHW8sy5duiCCgi3p2LGj3DIM1wLxA/yNChUqeGw+kYFF8PPzsz9lBTFkyZIlzaq+uwE4e/BcoBJ4OPBmZWe7T58+CNThhCPuDQwMtBhu7XB2jKNa/vnnn3mCwubNm4sWLepxgsftgPtv3bo1fmNiYlq1aiWH03AWKlWqBCOL17dq1SqkWrf9hISEeFy134xly5ahFJl1N/iOO6XhXbt2zZEjB5c6A168Ai51ERYWZnd+uHdBTQLbg9JsU2+PHDnisZ3GI3Ac1Hb1ewjof//+/dUBRR7ZunXrjh07uFRh/PjxFlWoj+jXrx+UFvofERGxfft2nqzgscXBDPgOXjdYdjDT8HPnzpFTxuTExYsXUf2SA4WqFTWf9bxOFVxUjNVncioqx48fV8dWwFU0q+EdPtVwjeYexaOGw5YFBwcPGTKkSpUquXLlQqwup8JHy5AhQ69evWrXrp0tWzZ4K3BpjdQ011EPi7rQ1ZgxYyCfPHlynTp1IiMjcXW2kqLFQqsOreEajYqq4UFBQXJjMLV3QOtol5RTuBvYpuk6K1euFIekSFxcnOFpnBKCXMhxRdpFJa8uumiYLJbu0Bqu0agwDachjKxTiqYhUBvBqFGjsC3Gd9JXUFLbnU5VsdqmCGH79u3FLhkCVo0bJh88cWgN12hUmIZnzZrVUIYYTJ8+3XB9MJS+kSAiZHjyt6zhLMymMYXyfD4aAihluYHWcI0mFTANz5Qpk6F0R0+dOtVwNXHTZD6xrDK25SHMNvGo4fRdBHn2h+GEVfVawzWaVJDaOtzhXOSjRo0a9PmK0NBQNZxOEdJwJiSfXJZgV11zwTD5eLhDa7hGo0IaLirtFOPwkSNH0tcLL126dAu6TdDi/2xgGC25J3YjIyPlGyPWr18PoTrlltAartFwaDq6/I0h1pZOqyeItnS41hUqVBg8eDANy73uRGQmIAkPD4+Ojo6KijL7hqTh3qgG1q5da7gW/KAZOOrnTak/3GzqrtZwjcYN6G3NmjUN5+o3Q4YMEdNsqT984MCBvXv3DggImDt3rjiE1qhkFCpU6Kr0LVGcMyQkBGeDD69OTCIMTyNe5s+fj+viorAyHgeP0ULdXOrCNEGjeTCBN446E1UunGG29hbkvzuRq2hykumDgajMaRGo+Ph4CMWsISinWKoMVkMsaMPo06dPzpw5udS5EpnF0GZDag5Q0Rqu0dwW/fv3V9eKJjlidWyMGDHCkLxo1YEXkC8g1py1Ay1EbTFZWGu4RnNb0JdG2Te9k5OTAwMDKVBHnCw+P0pYfMB79uzZbdu25VJz8ubN26pVKy6V0Bqu0dwu69atK1WqlOFcx37w4MGVKlUqXLiwGLgeGxsrL0O0f//+Bg0aWIyHqVatGn0cIkUSEhJKlixp4RQ4tIZrNN7i/Pnzp06dQhivTj4LDg729/ePi4uLiIioUaOGxaKxDucqtKjzLZaOJpYsWVKmTBl1fXGG1nCNxudA+Q8ePPibEzvrcyCultvhPZLkhEsV/g8a5b9jPqnUIAAAAABJRU5ErkJggg==>

[image3]: <data:image/png;base64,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>

[image4]: <data:image/png;base64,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>

[image5]: <data:image/png;base64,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>

[image6]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHYAAAArCAYAAACtt3w4AAAFoElEQVR4Xu2a3UvjShjG9+/MTUAKhSCEwqmwQSyFU8RcuAi9sQsGsexFhe2F9CDxogtSWCqHLJKFQ5fFBSssASkUghAKz3knX01Sq41NtzHmBwN20jRmnpn3a+YdcjLJu2hHTjbIhc0oubAZZX3Cmjqa2yIEoYzmtQnca2jullEuOX2Nq1H0jpwYhIS1xibMFTVrEnwSMDiRoRqAfsSBK0qQDjoYut8x/pHA8Qr08C05MQgIq0PhaZA5p/FFEWJp8SZsTO99rNW+BFfgAM19FSNY6NeZsA1o5vSqcV6he3JhlyG0Ys1rBYInxlbbX0GxeDBh/NKg0oosB8Xe7cKXdmLBfGB/kMBFDoVPg+n9ntjvOzACvWvjYYD23+4EFgvg6V3qV1b0W6kj4mMt6MeCL4ZwpCOwkOIzGWFwVrMHg+PK6NxFrt+2IdK1xrdA38SxHOLnYaBzjYx1dI4VKAeS+x4V24WkndngaWKgs+OttAIN+lLS2jBLIJJY5bOwWOalTM+Q0RsHOum7PCeifQt7ZVtpWRz2/0VjUmwiaF/SyqywjN8qKp6/5ZOZoSMSkY8MinZIv18ikx/o0494v2/0RYZyHbi4RoafRWc8DrXopVTyuLCEcVFxTQ8FUlUVxkv8bYghOlsFNP+bfm6X6LePgyHSCGqVnkkuABPyv9s0EZZ+bhIYUF0rJl8ub8H+BHOFJUNJK6rg+9ty0j7P0tDgBSjfw7bWNttFAeJ2Hb3foUvrY9yDbI+D6yJeAU8IC7uIoGx6/pZEuH4dszVxPP/6inLrp4Vl/GhOU6BNerE3qO3gk2u56n0E7YvxbxM1gWICjod0dhO4sn6eFxZOwcD3t3u9aT76Jpj618qF++YTclPHZVRONAyNAbofJRRSVlBZSFiWAqlVNjPZC/KonCcQJr8Wov6VcvP+YQWKnQaa6O1747KosDdoi557W6KJbfql+SwmLMPsox5MgdIS2KyaoH+lCd47kCmy9/yRRQGmY4prFzEm+8NsLT12syt381lcWERKjptpSUVWi+9fSxXUtmSo0epZSoklLJuh05KjgNbP6PWsMfWv/IZjcnlBgnyqJZDXr5aYwsL1OTFNzzzGfTRYcd2OLBvQVj1YceuTvn+V0GGuxyJTfCg6pjnlFiuesG4QlWTwZI0pmHhPA1Vl23grYmLBuG6htrFogOPyaH3YqZhxHA/lu9tFUfLwx3DBDZO0BU/0b+tHwvI7PlEmGhrcinZzRn0oVQnitozaX2xA4gnr1Yd5VuL0cbYaOS4gLOX6heC25HOkKXiyc9lEasYR2KBw/MqL/fZJjVjCunVrLlof1qHYq4Yyg3unZ3BSiBwkWD8LCWtHwyuqOtnHYKJbdysgtrAPlN55AoY8zwjd3UD/XQeVFPrb54VlW3gbCeWtzASF4hdK8PdokHZU57QE+Sr9tIbyFgVUe91ET1DEFpYCuw8UCYuH/VkTO9bRqjqnKfjtJjR35aaJp4W1NwGSKv6zbbvI7oh7WsI+GsOS/48NdO9GlFKxyNMVwdLR3pMhx2jKIyccYwv7ypkvbMIRsO2jI5vq/tGYqyHUurdNd4PWJq2E/WRr0rmwNslGwOY3p2IVjXxHF+w0Ig++KEO9jZljxiQX1hU1kQiYVr124h0Ci25Su6cRSw10zhuQmD876C3/zDm8eWFtk/nSCJgdKx0buPneRbteQcHbNGAtaobdfNA/GvOzZZvl+ldn5VpelJX72BcREjZU5E+4Rc0wDIq2uamQ3mfnKCqJvudGygnxhoW9QWdn9oR/Mq02sytifa0jlCPeM2Gds8fMJ9cvZ1fdMrxhYf8swzPJ8eN+j4nBqQRBECHVk/K1A7TcyeW5BV5wPn9IWaUoadYmbM5qyYXNKLmwGSUXNqPkwmaUXNiMkgubUXJhM0oubEb5H+PkKruiIi/aAAAAAElFTkSuQmCC>

[image7]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGIAAAAyCAYAAACnKw75AAAEhElEQVR4Xu2bwWvbOhzH93fqIhiBgimYwVJYDzOFhcdyycX0kENDeaGHDhrGyGN4hwVKYORRWooHj47hHTwogWEoiIAx/CbJSWvJTqNkSSr76QOC5KdEkfSVfvrJUp6BQQueyQbD02CE0AQjhCboL8StBw62ZGspcZ7b0LkmspmjtxATHzq7COpnoZyjLwkB/042pkTnTcDYAW8s52guxM2JBWinA/5EztGQOILgog8tGxd2dMoYvNcI8NuhnKG3EAg1YThndG2C8UdHNikRk6m7ue7QOqNHhKAkN9DdQRBJZn2FmIwA0ZFT7FE3w6pC3KMiBLCZXoP+T9GmrxC0Uc7HBS1aM9sSoqhtykKwSlpHPhA6tRBugXfVA8dupZlJCH3q+7rfxO+sTgTeAW3QL9kOfAH3buknBg3e6NGhDfvHlzyLXLShhvLTXpWtCQE+7UO69mUsykJ0dxrwmbdwzH8M7dKCMn4jeGflVF4dGi1hJFR0BhOAc9Xm9RB+kwyhhYq/p8L2hGB9KK5/ykLUDrx0pN0NaSFWbvT7R1KnFJHEEP4IIErkDInkEtq0QfmglcDwLeavmJ9ljRZG/5juOUohBKGfE8NYZSFmsA6ondyIxmkHjBaEmR02k3hy5CyRaXlz20MHQ5OX0xTM/hHm5T9OAD17Vg/1FMjFFKEsBIsIEd3cPbxfUogQei8QuF9i0fqhzgsWrXnG5y7UbRsa7yQhZRYIEX9x0w560Xsw0ijLxazT7AfbPCYEyF0+Be/3c7ZZUmIpIWqCV1lOiOlIFGN7ulDvsQ7A6du7EAKFijzKXNeUMnNL2ZkZ/+sCZuLs9fn78Y+QBhb32UqUxjXNOiALqzyzYRpRAaGj8jldhFYNW+5Jd6DzNnMzt5TN73Bb2rjwrA6W7D4V2J4QNGra6UK2hksIMYb+q8zIn0KGLT4S9/+h+Qd48YKtiH+McwHBDO6WXnuC6zrdZXVrwyWdBZYU0anyR0LQQCQatHjdTr8SiB+bjb88QO4Isq58CSHYIocB26eiOYng8m8HatQ/u4N5zmR52DowT1SMMLSkaUe+e+C+ZIs1nvvQbRGrCsEiRj44ClIhf7Kh2z5xzv1smlWFWIrSPWui1OmIagzkKm+O+Jsnm9ZOGlTUZLPeQvjHJXoMrkRJH4NzKnVCtw/d/4qjCP2FYNwOFUJCzZn40PteLAKjHEL8DzBCaIIRQhOUhZA3KiatLzGUhTBsFiOEJhghNMEIoQlGCE2ojhAJgWDQhoaFAeEa2G9c6F2UZzteGSHQXg/C7GHMbZ+fe69yUvcUVEOIyQia5/JznBhGh+ygaLtnGqtSDSG+srNiDI1PoiuKPqXn6e0rwawl1RAiYTfn8kKEZ7YR4umZXvPB7sKLbzpQWSHi6w6/kFyWfxtVUgj/yOIuCf+1+TPodVFBIQhgFrYejhZfdtaIygnBrsTYx/5W/2m0DqojBL9kgME5CwRz/5V42VdXKiOEy/4GfOJDJN3ibpgN3RYhfu7U6z5Jl311pRpCVAAjhCYYITTBCKEJvwG/9SeMItkSMwAAAABJRU5ErkJggg==>

[image8]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAaMAAADsCAYAAADZ7Mn5AAAfYUlEQVR4Xu3dS6gsSZnA8eqrre2r20c7NqKO43jHxQw4SKtQjN1zW3FcDIKjG22EQaRAFBG86GxkxI2LnsURXQwuBsfHFVEQHxxx5fYsdCeonI0ufLePtsf3o+Z8mRVVX35fZGZEVt2IvKf+AT9unS8j84vMioqvsur06cVisVgDAFCZCwAAUJoLAABQmgsAAFCaCwAAUJoLAABQmgsAAFCaCwAAUJoLAABQmgsAAFCaCwAABtx2220uhr25AABgxItf/OL161//ehfHZC4AABjw9re/fR2a3YbJXAAA0OO1r33tthBRjA7KBQAAEc973vO2Reh3v/vdReyK64PJXAAAYDz5yU/e3Q79Zb3+ycdesX7Z393l+mEyFwAALHa/NSf/NjXoL39pPPqpf17/6pP3tz79gNuvllv8t/xcAACg6HbP0x+3fsLtV9b/8W9/0xajT71i/ciNf14/7+4nrlM+tjs/P1+/7W1vc/FD+OMf/7i+/fbbXVx8+tOfbgqptN///vduey5pNrYnFwAAbOhm7zzueOxt60c/+YqmKD3yifvWz3rq49z+1m9+85umMNj4IUixufvuu108tG9961vrD33oQ+vf/va3rk8uaTa2JxcAgKOnP5obW3h/85lrTUH63WfGP7L79a9/PViMJG9gt42R9oxnPKOzr7RvfOMbrq9IydHXZ+yaTOACAHD05A4mFKKnPOUpbrsmC/Z//fvf9i7c2lgx+tWvftXklI/c3vve97rt8h/ahvbTn/7UFZ7Q5OfvfOc728cxYd9f/OIXTb8///nP60984hOun5z/H/7wh6bPo48+ui3Uus8DDzyw/tOf/tTEZVz2GAlcAACO2rve9a5mUZX2nOc8x23fR18xeulLX9oUP7mLeeYzn7l+wxve0OSXohj6hOK4XC7Xz3rWs5pjSQtFRdpzn/vc9dOf/vTtz5///OcHi6S0H/zgB83xXvWqVzU/S1EJ23/yk580sXe84x3NXdfp6Wnzs7TQJxShV77ylet77rln/cMf/rD5+UlPepLLN8AFAOCo/exnP2sWU10Igi9/+cujvvSlL7n9gr5iJE1/lyMF5MaNG51FX9rjH//47c9SHEIL2/V3RtKkQNhcwfe///3mDszGpb3xjW/cPpYipbd/97vf3eZ8zGMe0xTJJz5RfoGj3S6Ppcmdlj32ABcAgKP2y1/+sllM5V8dv++++5pC88UvfrH5t48UpL67kaFiJL8JJ8VEimBod93V/rdMclz5qEweh7sTKQJvectbOsewxeib3/ymy6W321iIy2/chf+2ym7X+7773e9eP/LII835fvazn23iMq73vOc9vdeghwsAwFF7zWte0yyq0q5eveq2a5kL7mAxCu2rX/3qNi53LpLjfe97X6dPuBO5//77t7+qLU0Xo49+9KNNzObSOZ///Oe7c5Am47zjjjui+0vRDPFXv/rVzePQwvdrL3rRi7bFM5ELAMDR000+irLbu65cLOhjfVqyyH/hC19w8dDCz6FAyF2G7vOSl7ykdz9p8n2T3R77uFGO/5WvfKU5vi5Gcq7SQhGW9uEPf7izn/wppJAz/DLD6173OpdX+tlCN8AFAACL8YJ020b4iwyPueKPYT3hCU9ojie/NSe/xSYfBerCI+3nP/95832LtJe//OXbfT/4wQ82feS7pfBRoi5W3/ve95qY/XgxNLmDCvvZbTKW8Btz8tFb2P7sZz97+5cnHn744W1/XWTe+c53NjEpPuH4md8XCRcAACx2H0eFduWxtiBdWT/8sfu2xehxCcVIFvE3velNnePqhf1zn/tcE5OCJHc59s7izjvv3N6ZvP/973fHl1++0AUqkKIiRUzat7/97c62j3zkI01c7trkYzu775UrV9Y//vGPmz5f+9rX3HYZo3xsKPtLbvkPa0Pc9h3gAgAAJTS5b/mru25fL25r47/43/avL4h//OusX2OG5wLAXuRvb0mz8ZJ0s9usoX5D2w6hbacujnmRO4PwEZoUns4fSv3UK9b/8PzdrzVjMhcAJrPNbi+laacrF99uU2OzPw/1PbS23drFaNfO3bb2bUnb7LZb0cP/80/rX97Y/S26/7txbf2MJz/W9cMkLgBMsjzZ747o5FT23y1ocoN1ehIvKMFps896vVotO3Fp5yfdmN6mx6l/lraM7BMsVydNnxOTzx5f7g5tPKZtbTGSZreH8+u7Dnaf1cmpJN/+HO5Sl0u/7yE0x978GytG7fiWm3/9/oDiAsBEq8FFabfIt/30tuHmjxffr+1n29A+sZi0k83iHd7Zy+PV7q+gbGNWp23uzJp2ftLpc7qK9N+06LGa1p5fKPqh6Rwuplp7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>
