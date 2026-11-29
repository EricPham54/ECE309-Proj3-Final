# Final Project Design Log
**Author:** Eric Pham · **P2 code used:** instructor reference · **P3 code used:** instructor reference
**Tools used:** The AI assistant I used is Claude’s Sonnet model. I used it to understand the Project 3 spec, the overall context of this project for the AI miniharness, and the C++ standard library functions. Specifically, I used it to understand how to use std::pair with the MinHeap and the unordered_map in skill_index.cpp, how to use standard library linked list functions, for better context of how the final project files and functions work with the provided files, how the insert function in memory_index.cpp manipulates the non-reference parameter, how to use MinHeap<std::pair<int,std::size_t>> for context_builder.cpp, when not to use “auto” for loops in context_builder.cpp, how the programs_ vector should function with the other parts of the mini harness for policies, how the provided types in policy.h work, how to iterate through patterns_ with a reference string in policies.cpp, how to use std::move with a standard library push function for the add function of policy_chain.cpp, what the enum means for decision::kind::deny, how to return an empty vector in skill_index.cpp, general data structures, understanding what the test cases need/want, how to use a random number generator for the test file, how to do the counting time feature for the test file, and when to use “std::uint64_t” over “auto” on the bst_remove_leaf_and_one_child test in test_final.cpp. I also used it to see if my code made sense, debugging the test file, how to optimize the test file with helper functions, and learning to put void(req) for RateLimitPolicy::evaluate in policies.cpp for the compiler to compile without warnings.

## 1. LRU cache: why get and put are O(1)
For a get() hit on a middle node n, move_to_front(n) calls unlink(n) and push_front(n). unlink(n) writes “n->prev->next = n->next”, “n->next->prev = n->prev”, "n->prev = nullptr" and “n->next = nullptr”. push_front(n) writes “n->prev = nullptr”, “n->next = head_”, “head_->prev = n” and “head_ = n”. tail_ does not change throughout these. For a put() that evicts, the victim is tail_. unlink(victim) writes “victim->prev->next = nullptr” and “tail_ = victim->prev”, then clears the victim’s prev and next pointers. After the victim is erased from “map_” and deleted, the new node goes through the four write lines in push_front. As for why they are both O(1), both functions make a fixed number of pointer writes plus one hash lookup or erase with map_.find(n), which is O(1) because of the constant number of executions that doesn’t really change.

## 2. Heap and top_k
top_k keeps a MinHeap of at most k items, with the minimum of its k items on top. Each of the (n) items costs one comparison with the top. An item that is better than the top also causes one “pop” and one “push”, which is an O(log k) for each operation. The total is O(n log k), while sorting everything is O(n log n). For 100,000 random numbers with k = 10, top_k took 8.329 ms and std::sort took 66.794 ms, so the standard library sort took about eight times longer.


## 3. BST height
For ids 1..1000, the height was 1000 when they were inserted in order and 25 when they were shuffled. For in-order, each new id is larger than every earlier id, so it becomes the right child of the previous node; the tree is a linked list, which degenerates the tree every time a new id is inserted. This causes find() to iterate through the entire tree with n nodes, so it is O(n) instead of O(log n). An AVL tree would fix this by rotating after each insert and remove, which keeps the height at a minimum of 1.44*log_2(n).

## 4. Three colors in DFS
Gray means a node is on the current path, and black means it is finished. They must be different because a cycle exists only when the DFS reaches a gray node. For the example of a visited/not-visited DFS reporting a cycle that isn’t there, let vertex a require vertex b and vertex c, and let both vertex b and c require vertex d. The DFS visits vertex a, then vertex b, then vertex d. Then, when the DFS reaches vertex c and sees vertex d again, a visited/not-visited DFS reports a cycle because it detects vertex d as visited, but there is no loop because it doesn’t lead to any other vertex. With three colors, vertex d is black and is skipped, so the order is d, b, c, a.

## 5. Inverted index vs. linear scan
| documents | index (ms/query) | linear (ms/query) |
|---|---|---|
| 100   | 0.041 | 3.158   |
| 1,000 | 0.101 | 32.744  |
| 5,000 | 0.415 | 156.952 |
 
The linear scan grew roughly proportionally to the document count, because it has to re-read every document. The index only iterates through the posting lists of the query words, so it was about 77, 324 and 378 times faster at the respective three sizes. Its time still grew, because each word appears in more documents as more documents are added, so its posting lists still get longer.

## 6. Threat model
The default policy chain defends against “;”, “|”, “&”, “`”, “$(”, “>”, “<”, “rm -rf”, “sudo”, denies programs that are not on the allowlist, asks for confirmation before “git”, “make”, “g++” and “python3”, and allows only five commands per 60 seconds. It does not stop an allowed program from doing harm, which includes “python3” because it’s on the allow list, and any python3 command that avoids the blocked patterns can still run arbitrary commands. The pattern check only matches substrings, so it is easy to get around with “python3”. The rate limit also doesn’t prevent any bad commands from being processed.

## 7. What I would design differently
One thing that I would design differently is to implement memory_index.cpp with AVL rotations to prevent the problem of having a BST with a height of 1000 after inserting 1..1000 ids in order. 
