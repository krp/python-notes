# collections — Counter, defaultdict, deque

Specialized container types. More expressive than raw dict/list for common patterns. Standard library.

## Counter — frequency counting

```python
from collections import Counter

# Count any iterable
c = Counter(["cat", "dog", "cat", "bird", "cat"])
c["cat"]        # 3
c["elephant"]   # 0 (no KeyError!)
c.most_common(2)  # [("cat", 3), ("dog", 1)]

# Mathematical operations
a = Counter(a=3, b=1)
b = Counter(a=1, b=2, c=5)
a + b    # Counter({'c': 5, 'a': 4, 'b': 3})
a - b    # Counter({'a': 2})  — keeps only positive counts
a & b    # Counter({'a': 1, 'b': 1})  — min of each
a | b    # Counter({'c': 5, 'a': 3, 'b': 2})  — max of each
```

Counts from any iterable — log lines, status codes, IP addresses. `most_common(n)` replaces `sorted(dict.items(), key=lambda x: -x[1])`.

## defaultdict — missing-key factory

```python
from collections import defaultdict

# Group by key without checking existence
videos_by_tag = defaultdict(list)
for video in videos:
    for tag in video.tags:
        videos_by_tag[tag].append(video)

# Counter-style accumulation
word_counts = defaultdict(int)
for word in text.split():
    word_counts[word] += 1

# Nested dicts without KeyError
tree = lambda: defaultdict(tree)
config = tree()
config["aws"]["region"] = "ap-southeast-2"
```

The factory is called every time a missing key is accessed. `defaultdict(int)` → `0`, `defaultdict(list)` → `[]`, `defaultdict(set)` → `set()`. No more `if key not in d: d[key] = []`.

## deque — fast double-ended operations

```python
from collections import deque

# O(1) append/pop from both ends
q = deque([1, 2, 3])
q.append(4)         # [1, 2, 3, 4]
q.appendleft(0)     # [0, 1, 2, 3, 4]
q.pop()             # 4
q.popleft()         # 0

# Bounded length — auto-evicts oldest
recent = deque(maxlen=100)
for event in stream:
    recent.append(event)  # drops oldest when full

# Rotate
d = deque([1, 2, 3, 4, 5])
d.rotate(2)          # [4, 5, 1, 2, 3]
d.rotate(-1)         # [5, 1, 2, 3, 4]
```

`list.pop(0)` is O(n) — shifts all elements. `deque.popleft()` is O(1). Use `deque` for FIFO queues, sliding windows, and bounded buffers.

## When to use which

| | `list` | `deque` | `defaultdict` | `Counter` |
|---|---|---|---|---|
| Random access | O(1) | O(n) | — | — |
| Push/pop right | O(1) | O(1) | — | — |
| Push/pop left | O(n) | O(1) | — | — |
| Missing key | KeyError | — | Factory | 0 |
| Frequency | Manual | — | Manual | Built-in |
