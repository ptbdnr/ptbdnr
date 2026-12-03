# Discover

Functional Requirements: UX, features, session memory, continous improvement

Scale (traffic): DAU, Request/User/Day, request type split

Constraints: session duration, memory, latency, deployment target (hyperscaler or edge, power budget)

Input data:

* Numeric: min/max, negative, zero, null, `float("inf")`, if 2+ params then magnitude difference
* Array: emtpy, null, singleton, all same, (un)sorted, (non)decreasing, (non)constant change, outliers at end
* String: ANSII vs. Unicode (special chars)
 
Quality: test first?

# Design

[BigO](https://www.bigocheatsheet.com/)

Brute force first (verbal only)

* enumerate/simulate then sort & filter
* state O() time and space
* identify bottleneck: duplicate/expensive work, unnecessary/temporary storage
* weight: speed, memory, accuracy
* trade-off: batch vs stream
* network partition (CAP): consistency vs availability


Optimised (verbal then code)

* Python idiomatic: list comprehension, generative `yield` function, swap operator (`a,b=b,a`)


# Develop

class @staticmethod

edge-case first

side effect idempotency (mutable input objects)

helper functions, Single Responsibility Principle (SRP) 

meaningful white space, comments

QA: dry-run normal and boundary cases, check invariants, termination, off-by-one errors

state O() time and space


# Data Stuctures

inmutable: int, float, str, tuple

mutable: set, list, hashmap

operations: 
* create, destroy
* read at index/start/end (peak)
* insert/update at index/end/start
* delete at index/end/start
* find by key
* sort by key, reverse
* size, is_empty

## Hashmap

hash_function(key) = value, key must be inmutable

expected insertion O(1), but if collision (hash_fun(key1) == hash_fun(key2)), resolution: value is collection of n items, insertion O(n)

read is O(1)

```python
map = dict()

from collections import defaultdict

map_n = defaultdict(int)
asset map_n[key] == 0

map_l = defaultdict(list)
asset map_l[key] == []

from collections import OrderedDict

sorted_map = OrderedDict()
sorted_map['a'] = 1
sorted_map['b'] = 2
[assert k == "ab"[i] for i, k in enumerate(sorted_map.keys()]

from collections import Counter
counter_map = Counter(['abbccc')
assert counter_map['a'] == 1
assert counter_map['b'] == 2
assert counter_map['c'] == 3
```

## Set

initialization

operators: intersect | add & remove -{...}

## Array

```python
arr = []
assert typeof(arr) == list
arr.append(val)
arr.pop()  # pop_right
arr.extend([val_1, val_2])
```

## Linked List

### Singly Linked List

```python
class Node:
    val: int
    next: "Node"

    def __init__(self, val: int, next: Node = None):
        self.val = val
        self.next = next

head = Node(1, None)
next = Node(2, None)
head.next = next

tail = Node(3, None)
next.next = tail
```

### Doubly Linked List

* Each node stores a value, `prev`, and `next`; traversal works in both directions.
* Insert/delete: O(1) when the relevant node references are known. Search/index access: O(n).
* With head and tail pointers, insertion/removal at either end is O(1).
* Space: O(n), with an extra pointer per node compared with a singly linked list.
* Update both neighboring links and head/tail pointers. Check empty, single-node, and end-node cases.
* Use cases: bidirectional navigation; LRU cache combined with a hashmap.


## Stack (LIFO)

* Last In, First Out: insert and remove at the same end (the top).
* Python list: push `stack.append(x)`, pop `stack.pop()`, peek `stack[-1]`.
* Push/pop: amortized O(1); peek: O(1); search: O(n); space: O(n).
* Use cases: DFS, backtracking, undo history, matching brackets.
* Check for an empty stack before popping or peeking; otherwise Python raises `IndexError`.


## Queue (FIFO)

* First In, First Out: enqueue at the back, dequeue from the front.
* Python `collections.deque`: enqueue `queue.append(x)`, dequeue `queue.popleft()`, peek `queue[0]`.
* Enqueue/dequeue/peek: O(1); search: O(n); space: O(n).
* Avoid `list.pop(0)`: it shifts the remaining elements and takes O(n).
* Use cases: BFS, task scheduling, processing items in arrival order.
* Check for an empty queue before dequeuing or peeking; otherwise Python raises `IndexError`.

## Tree

A tree is a connected graph with no cycles. Choosing a root defines parent-child relationships.

* Root: the top node; has no parent.
* Parent/child: directly connected nodes; every non-root node has exactly one parent.
* Leaf: a node with no children.
* Subtree: a node and all its descendants.
* Depth: number of edges from root → node; root depth is 0.
* Height: number of edges on the longest path from node → leaf; leaf height is 0. Tree height is the root's height.

**Branching**:
* Binary tree: at most 2 children per node, distinguished as `left` and `right`.
* N-ary (`k`-ary) tree: at most `k` children per node. A general tree has no fixed child limit.

General tree node (not a trie-specific implementation):

```python
class TreeNode:
    def __init__(self, val: int) -> None:
        self.val = val
        self.children: list["TreeNode"] = []


root = TreeNode(1)
root.children.append(TreeNode(2))
```

**Binary tree shapes**:
* Full: every node has exactly 0 or 2 children. For a full `k`-ary tree, this becomes 0 or `k`.
* Complete: every level is full except possibly the last, which fills left to right.
* Perfect: every level is completely filled; also full, complete and balanced.
* Skewed/degenerate: a chain of nodes; with `n` nodes, height is `n - 1`.

**Ordering (BST)**:
* Binary search tree: **all** keys in the left subtree are smaller than the node's key; **all** keys in the right subtree are larger. Handle duplicates consistently, e.g. store a count per key.
* Useful for ordered lookup and range queries. Search/insert/delete take `O(h)`: `O(log n)` when balanced, `O(n)` when skewed.

**Balancing**:
* Balanced: height stays `O(log n)`, keeping paths short.
* Unbalanced: height can grow to `O(n)`; a chain is the worst case.
* AVL: self-balancing BST; at every node, left/right subtree heights differ by at most 1.
* Red-black: self-balancing BST using color rules to guarantee `O(log n)` height; less strictly balanced than AVL.

**Specialized trees**:
* Binary heap: complete binary tree with `parent <= child` (min-heap) or `parent >= child` (max-heap). Used for priority queues; does not enforce BST ordering.
* Trie: edges represent key parts (usually characters); paths represent prefixes. An end-of-word marker distinguishes a stored word from a prefix. Useful for autocomplete; not necessarily binary.

**Binary tree traversal**:
* DFS: preorder `(node, left, right)`, inorder `(left, node, right)`, postorder `(left, right, node)`. BST inorder is sorted.
* BFS: level-order traversal, using a queue.
* Full traversal takes `O(n)` time. Recursive DFS uses `O(h)` stack space; BFS uses `O(w)` queue space, where `w` is the maximum level width.

## Graph

adjacency list/matrix

## Heap

```python
from heapq import heapify, heappush, heappop
min_heap = []
[heappush(heap, i) for i in [1,2,3]]
min_heap = heapify([1, 2, 3])
min_val = heappop(min_heap)

min_heap = heapify([(1, 'a'), (2, 'b')])  # (val: num,label: any)
heappush(min_heap, (3, 'c'))
while min_heap:
    (val, label) = heappop(min_heap)

max_heap = []
[heappush(heap, -1 * i) for i in [1,2,3]]
max_heap = heapify([-1, -2, -3])
max_val = -1 * heappop(max_heap)
```

binary heap

## Graph


# Algorithms

## Binary Search

```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

```python
from bisect import bisect_left
def binary_search(arr, target):
    i = bisect_left(arr, target)
    return i if i < len(arr) and arr[i] == target else -1
```

## Modulo aritmetic

```python
4%3 == 1
-1 % 4 = 3
divmod(x,y) == (x // y, x % y)
divmod(7,3) == (2,1)
```

## Largest 2^n < K

```python
exp = 0
while 2 **(exp+1) < K:
  exp += 1
return 2**exp
```

## Tree Travelsal

In-order traversal

Pre-order traversal

Post-order traversal

## DFS

LIFO, O(n) or O(h) where h is depth

```python
def dft(head: Node) -> set:
    seen, stack = set(), [head]
    while stack:
        curr = stack.pop()
        if curr not in seen:
            seen.add(curr)
            stack.extend([n for n in curr.neighbours])
    return seen
```

## BFS

```python
from collections import dequeue
def bfs(head: Node) -> set:
    seen, queue = {head}, dequeue([head])
    while queue:
        curr = queue.pop()
        for n in curr.neighbours:
            seen.add(n)
            queue.append(n)
    return seen
```

## Dijkstra's algorithm

topological sort

## Kruskal's algorithm

## Prim's algorithms

## Tarjan's algorithm

## Floyd-Warshall algorithm

## Greatest Common Divisor

## Least Common Multiplier

## Check for Primality

## Sort

Merge Sort

Quick Sort

Radix Sort

## 2D grid travel

```python
dirs = [(0,1), (1,0), (0,-1), (-1,0)]
dirs[5 % len(dirs)] == (1,0)
```

# Binary Operations

AND `&`

```python
x & 0s = 0s
x & 1s = x
x & x = x
```

OR `|`

```python
x | 0s = x
x | 1s = 1s
x | x = x
```

NOT `~`

XOR `^`

```python
x^0s = x
x^1s = ~x
x^x = 0s
```

Left Shift `<<`

Right Shift `>>`



# Printouts

## Coding

Copy this standalone document into a `.tex` file and compile with pdfLaTeX or Tectonic, of use a studio like [OverLeaf](https://www.overleaf.com/). The two-column A4 recap includes a condensed [Big-O Cheat Sheet](https://www.bigocheatsheet.com/), with implementation assumptions noted below the tables.

```latex
\documentclass[10pt,a4paper]{article}
\usepackage[T1]{fontenc}
\usepackage[margin=10mm]{geometry}
\usepackage{amsmath,multicol,enumitem}
\pagestyle{empty}
\setlength{\parindent}{0pt}
\setlength{\parskip}{1pt}
\setlength{\columnsep}{6mm}
\setlength{\multicolsep}{4pt}
\setlist[itemize]{leftmargin=*,nosep,topsep=2pt}
\newcommand{\topic}[1]{\par\smallskip\textbf{#1}\par\nopagebreak}

\begin{document}
{\large\bfseries Programming -- Recall Sheet}\hfill Python 3
\fontsize{9}{10}\selectfont
\begin{multicols}{2}
\raggedcolumns
\raggedright

\topic{Discover, design, develop}
\begin{itemize}
\item Clarify I/O, features, scale (traffic, sessions),
deployment, latency and memory limits.
\item Test empty/null/singleton, duplicates, sorted/reversed,
outliers; zero/negative/large/infinite values; Unicode.
\item Explain brute force and its time/space; find the
bottleneck. Remove repeated work and wasted storage.
\item Weigh speed/memory/accuracy, batch/streaming.
CAP: during a partition, consistency vs.\ availability.
\item Small helpers, clear names; avoid unintended mutation;
idempotent retries. Dry-run boundaries; check invariants,
termination, off-by-one errors and final complexity.
\end{itemize}

\topic{Big-O essentials}
Growth: $1 < \log n < n < n\log n < n^2 < n^3 < 2^n < n!$.
$O$ = upper bound, $\Omega$ = lower, $\Theta$ = tight;
these are not synonyms for worst, best and average cases.
Drop constants/lower terms; add sequential costs,
multiply nested work. Amortized bounds cover a sequence
of operations, not an average over random inputs.

\topic{Big-O: data structures}
Table entries mean $O(\text{entry})$; $n$ = item count.
Average time below; all rows use $O(n)$ storage.
Access = index; find = key/member lookup; -- = no index API.

{\footnotesize
\setlength{\tabcolsep}{3pt}
\begin{tabular*}{\linewidth}{@{\extracolsep{\fill}}lcccc@{}}
\textbf{Structure} & \textbf{Access} & \textbf{Find} & \textbf{Ins.} & \textbf{Del.} \\
\hline
Array/list       & $1$ & $n$      & $n$      & $n$      \\
Stack/queue      & --  & $n$      & $1$      & $1$      \\
Singly/doubly linked & $n$ & $n$   & $1$      & $1$      \\
Hash table       & --  & $1$      & $1$      & $1$      \\
Unbalanced BST   & --  & $\log n$ & $\log n$ & $\log n$ \\
AVL/red-black    & --  & $\log n$ & $\log n$ & $\log n$ \\
\hline
\end{tabular*}\par
}

\textbf{Caveats:} hash-table worst case $O(n)$.
Unbalanced BST averages assume random insertion order;
worst $O(n)$, vs.\ AVL/red-black worst $O(\log n)$.
Assume constant-time hashing/comparisons.

Stack/queue updates are at the ends; linked-list updates
need node/predecessor references. Dynamic-array append
is amortized $O(1)$, worst $O(n)$; pop last $O(1)$ amortized.

\textbf{Python:} dict keys/set members must be hashable.
Numbers/strings/tuples are immutable; tuples are hashable
only if every element is. Lists/dicts/sets are mutable.
Stack: list \verb|append| / \verb|pop| (LIFO).
Queue: \verb|collections.deque|, \verb|append| /
\verb|popleft| (FIFO).

\textbf{Heap:} min at \verb|h[0]| in $O(1)$;
\verb|heappush| / \verb|heappop| $O(\log n)$.
\verb|heapify(h)| mutates in place in $O(n)$ and returns
\verb|None|. Negate priorities for a max-heap.

\textbf{BST:} left keys $<$ node $<$ right keys
(choose a consistent duplicate policy); operations $O(h)$.
\textbf{Trie:} prefix lookup $O(L)$ for key length $L$.

\textbf{Tree shapes:} full = 0 or 2 children;
complete = all levels full except possibly the last,
filled left to right;
perfect = full with all leaves at the same depth.

\textbf{Graph:} adjacency list space $O(V+E)$;
matrix $O(V^2)$ with $O(1)$ edge lookup.

\topic{Python reminders}
\verb|defaultdict(int)| counts; \verb|defaultdict(list)|
groups; \verb|Counter(items)| tallies frequencies.
Dicts preserve insertion order, not sorted order.

Sets: union \verb!a | b!, intersection \verb|a & b|,
difference \verb|a - b|. Empty set: \verb|set()|.

\verb|enumerate| gives index/value; \verb|zip| pairs items;
\verb|a, b = b, a| swaps. Comprehensions build collections;
\verb|yield| produces values lazily.

\topic{Search and traversal}
\textbf{Binary search:} sorted input or a monotone
predicate; $O(\log n)$ with constant-time indexing.
Inclusive bounds: \verb|lo = 0|, \verb|hi = n - 1|;
loop while \verb|lo <= hi|, \verb|mid = (lo + hi) // 2|.
Discard with \verb|lo = mid + 1| or \verb|hi = mid - 1|.

\verb|i = bisect_left(a, x)| finds the first position
with value $\ge x$; check \verb|i < len(a)|
and \verb|a[i] == x| before reporting a match.

\textbf{DFS:} stack/recursion; explore depth first.
\textbf{BFS:} FIFO queue; shortest paths by edge count
in unweighted graphs. Mark visited when enqueuing.
Both take $O(V+E)$ time with adjacency lists and
$O(V)$ worst-case auxiliary space.

\textbf{Tree traversal:} preorder NLR, inorder LNR,
postorder LRN (N = node). BST inorder is sorted.
Recursive tree DFS uses $O(h)$ stack; BFS uses
$O(w)$ queue for maximum level width $w$.

\topic{Graph algorithm selection}
\textbf{Dijkstra:} single-source shortest paths,
nonnegative edge weights; min-heap, relax edges,
skip stale entries. $O((V+E)\log V)$ with a binary heap.

\textbf{Topological sort:} DAG dependency order.
Kahn: enqueue zero-indegree nodes, remove outgoing
edges; fewer than $V$ processed means a cycle.
$O(V+E)$.

\textbf{Minimum spanning tree:} undirected weighted graph.
Kruskal sorts edges and uses union-find to reject cycles:
$O(E\log E)$. Prim grows a tree via the cheapest crossing
edge: $O(E\log V)$ with a heap. A disconnected graph
needs a spanning forest.

\textbf{Tarjan:} strongly connected components using DFS,
discovery indices, low-link values and an active stack;
$O(V+E)$.

\textbf{Floyd--Warshall:} all-pairs shortest paths;
intermediate vertex $k$ is the outer loop.
$d_{ij}\gets\min(d_{ij},d_{ik}+d_{kj})$.
$O(V^3)$ time, $O(V^2)$ space; negative cycles invalidate
affected shortest paths.

\topic{6. Big-O: sorting}
Entries mean $O(\text{entry})$. Space is worst-case
auxiliary storage, including recursion and temporary output.

{\footnotesize
\setlength{\tabcolsep}{3pt}
\begin{tabular*}{\linewidth}{@{\extracolsep{\fill}}lcccc@{}}
\textbf{Sort} & \textbf{Best} & \textbf{Average} & \textbf{Worst} & \textbf{Space} \\
\hline
Quick     & $n\log n$ & $n\log n$ & $n^2$    & $n$   \\
Merge     & $n\log n$ & $n\log n$ & $n\log n$ & $n$  \\
Tim (Python) & $n$    & $n\log n$ & $n\log n$ & $n$  \\
Heap      & $n\log n$ & $n\log n$ & $n\log n$ & $1$  \\
Insertion/bubble & $n$ & $n^2$    & $n^2$     & $1$  \\
Selection & $n^2$    & $n^2$     & $n^2$     & $1$  \\
Counting  & $n+k$    & $n+k$     & $n+k$     & $n+k$ \\
Radix     & $d(n+b)$ & $d(n+b)$  & $d(n+b)$  & $n+b$ \\
Bucket    & $n+k$    & $n+k$     & $n^2+k$   & $n+k$ \\
\hline
\end{tabular*}\par
}

$k$ = key range/bucket count; $d$ = digits; $b$ = radix.
Bubble best case needs early exit; bucket average assumes
uniform spread over $k=\Theta(n)$ buckets, with insertion
sort inside buckets.
Counting/radix use stable counting passes.
Quicksort's usual recursion stack is average $O(\log n)$,
worst $O(n)$; recursing only on the smaller side caps
stack space at $O(\log n)$.

Python sorting is stable: \verb|sorted(a, key=...)|
returns a new list; \verb|a.sort(key=...)| mutates and
returns \verb|None|. Merge stability: take left on ties.
Quick/heap/selection are typically unstable.

\topic{Arithmetic and grids}
\verb|divmod(a, b)| gives \verb|(a // b, a % b)|.
For $b>0$, $0\le a\bmod b<b$; \verb|-1 % 4 == 3|.

\textbf{GCD:} repeat \verb|a, b = b, a % b| until
\verb|b == 0|; return \verb|abs(a)|.
\textbf{LCM:} zero if either input is zero, otherwise
\verb|abs(a // gcd(a, b) * b)|.

\textbf{Primality:} $n<2$ is not prime; test divisors
while $d^2\le n$; trial division is $O(\sqrt n)$.
For integer $K>1$, largest power of two $<K$:
\verb|1 << ((K - 1).bit_length() - 1)|.

\textbf{Grid:} four neighbors via
\verb|[(0,1), (1,0), (0,-1), (-1,0)]|.
Check row/column bounds; rotate direction with
\verb|(i + 1) % 4|.

\topic{Bit operations}
AND \verb|&|, OR \verb!|!, XOR \verb|^|, NOT \verb|~|;
shifts \verb|<<| / \verb|>>|.
$x\mathbin{\&}0=0$; $x\mathbin{\&}x=x$;
$x\mathbin{|}0=x$; $x\oplus0=x$; $x\oplus x=0$.
Python integers: \verb|~x == -x - 1|.

For $x>0$: \verb|x & (x - 1)| clears the lowest set bit;
\verb|x & -x| isolates it. Power of two iff
\verb|(x & (x - 1)) == 0|.
For $k\ge0$, \verb|x << k| multiplies by $2^k$;
\verb|x >> k| is floor division by $2^k$.

\end{multicols}
\end{document}
```

# PyTorch

Flow: load/split -> tokenize -> batch -> add LoRA -> train/evaluate -> save.
CPU example: AG News (`text`, `label`, 4 classes), splitting its training data for validation.

```python
import torch
from datasets import load_dataset
from torch.utils.data import DataLoader
from transformers import AutoTokenizer, AutoModelForSequenceClassification
from peft import get_peft_model, LoraConfig, TaskType

MODEL_NAME = "distilbert/distilbert-base-uncased"
dataset = load_dataset("ag_news", split="train").train_test_split(
    test_size=0.1, seed=42
)
tokenizer = AutoTokenizer.from_pretrained(MODEL_NAME)

def tokenize_dataset(examples):
    return tokenizer(
        examples["text"], padding="max_length", truncation=True, max_length=128
    )

encoded_ds = dataset.map(tokenize_dataset, batched=True, remove_columns=["text"])
encoded_ds = encoded_ds.rename_column("label", "labels")
encoded_ds.set_format("torch")
train_loader = DataLoader(encoded_ds["train"], batch_size=16, shuffle=True)
val_loader = DataLoader(encoded_ds["test"], batch_size=16, shuffle=False)

model = AutoModelForSequenceClassification.from_pretrained(MODEL_NAME, num_labels=4)
lora_config = LoraConfig(
    task_type=TaskType.SEQ_CLS,
    target_modules=["q_lin", "v_lin"],  # DistilBERT attention projections
    modules_to_save=["pre_classifier", "classifier"],
    r=8, lora_alpha=16, lora_dropout=0.05,
)
model = get_peft_model(model, lora_config)
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3)

for epoch in range(2):
    model.train()
    for batch in train_loader:
        optimizer.zero_grad()
        outputs = model(**batch)
        outputs.loss.backward()
        optimizer.step()

    model.eval()
    correct, total = 0, 0
    with torch.no_grad():
        for batch in val_loader:
            predictions = model(**batch).logits.argmax(dim=-1)
            correct += (predictions == batch["labels"]).sum().item()
            total += batch["labels"].size(0)
    print(f"Epoch {epoch + 1}: validation accuracy = {correct / total:.3f}")

model.save_pretrained("distilbert-lora")
tokenizer.save_pretrained("distilbert-lora")
```

PEFT saves adapters/head, not the base model. Tokenizers must match their model.
Other tokenizer APIs (separate alternatives, not replacements in the flow above):

```python
from transformers import AutoTokenizer
import tiktoken

t5_tokenizer = AutoTokenizer.from_pretrained("google/flan-t5-small")
gpt2_encoding = tiktoken.get_encoding("gpt2")
token_ids = gpt2_encoding.encode("example text")
```

Self-contained toy example: a binary-loss gradient.

```python
import torch
import torch.nn.functional as F
from torch.autograd import grad

x1 = torch.tensor(2.0)
y = torch.tensor(1.0)
w1 = torch.tensor(0.5, requires_grad=True)
b = torch.tensor(0.0, requires_grad=True)
p = torch.sigmoid(x1 * w1 + b)
loss = F.binary_cross_entropy(p, y)
(grad_L_w1,) = grad(loss, w1, retain_graph=True)  # only needed to reuse the graph
```

A two-class neural network. Cross-entropy takes raw logits and integer class labels; softmax is only needed to obtain probabilities.

```python
import torch
import torch.nn.functional as F
from torch.utils.data import DataLoader, TensorDataset


class NN(torch.nn.Module):
    def __init__(self, num_inp: int, num_out: int) -> None:
        super().__init__()
        self.layers = torch.nn.Sequential(
            torch.nn.Linear(num_inp, 100),
            torch.nn.ReLU(),
            torch.nn.Linear(100, num_out),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        logits = self.layers(x)
        return logits


x = torch.tensor([[0.0, 0.0], [0.0, 1.0], [1.0, 0.0], [1.0, 1.0]])
targets = torch.tensor([0, 0, 1, 1], dtype=torch.long)
train_loader = DataLoader(TensorDataset(x, targets), batch_size=2, shuffle=True)
model = NN(num_inp=x.shape[1], num_out=2)
opt = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-2)
NUM_EPOCHS = 2
for epoch in range(NUM_EPOCHS):
    model.train()  # training behavior for dropout/BatchNorm
    for xb, yb in train_loader:
        opt.zero_grad()  # clear grads, otherwise gradients accumulate
        logits = model(xb)
        loss = F.cross_entropy(logits, yb)
        loss.backward()  # accumulate grad
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        opt.step()  # update params
model.eval()  # dropout off; BatchNorm uses running statistics
with torch.no_grad():
    probabilities = torch.softmax(model(x), dim=1)
```
