```
> prelude.ts@0.4.0 benchmarks /home/emmanuel/home/prelude.ts
> tsc && node ./dist/benchmarks/bench.js

immList, immSet are the immutablejs list,set... https://facebook.github.io/immutable-js/
node version: v8.8.0

n = 200
Vector.toArray x 558,038 ops/sec ±0.46% (89 runs sampled)
LinkedList.toArray x 817,297 ops/sec ±0.62% (92 runs sampled)
immList.toArray x 143,802 ops/sec ±1.15% (87 runs sampled)
Fastest is LinkedList.toArray

n = 10000
Vector.toArray x 7,429 ops/sec ±0.57% (88 runs sampled)
LinkedList.toArray x 16,017 ops/sec ±0.90% (88 runs sampled)
immList.toArray x 1,708 ops/sec ±0.96% (90 runs sampled)
Fastest is LinkedList.toArray

n = 200
Vector.take x 1,610,267 ops/sec ±1.14% (91 runs sampled)
Array.slice x 1,308,855 ops/sec ±0.58% (91 runs sampled)
immList.take x 759,350 ops/sec ±1.27% (89 runs sampled)
LinkedList.take x 182,836 ops/sec ±0.75% (65 runs sampled)
Fastest is Vector.take

n = 10000
Vector.take x 1,147,877 ops/sec ±1.63% (91 runs sampled)
Array.slice x 40,462 ops/sec ±0.74% (90 runs sampled)
immList.take x 525,268 ops/sec ±0.89% (89 runs sampled)
LinkedList.take x 3,481 ops/sec ±1.60% (90 runs sampled)
Fastest is Vector.take

n = 200
Vector.filter x 116,458 ops/sec ±0.75% (90 runs sampled)
Array.filter x 199,274 ops/sec ±1.10% (89 runs sampled)
immList.filter x 26,460 ops/sec ±2.72% (80 runs sampled)
LinkedList.filter x 164,082 ops/sec ±0.95% (88 runs sampled)
Fastest is Array.filter

n = 10000
Vector.filter x 1,773 ops/sec ±1.89% (87 runs sampled)
Array.filter x 3,725 ops/sec ±0.51% (92 runs sampled)
immList.filter x 550 ops/sec ±1.32% (88 runs sampled)
LinkedList.filter x 4,168 ops/sec ±0.99% (90 runs sampled)
Fastest is LinkedList.filter

n = 200
Vector.map x 84,988 ops/sec ±1.08% (92 runs sampled)
Array.map x 302,862 ops/sec ±0.64% (90 runs sampled)
immList.map x 31,207 ops/sec ±3.24% (80 runs sampled)
LinkedList.map x 89,669 ops/sec ±0.93% (77 runs sampled)
Fastest is Array.map

n = 10000
Vector.map x 1,393 ops/sec ±1.88% (90 runs sampled)
Array.map x 6,476 ops/sec ±0.53% (92 runs sampled)
immList.map x 549 ops/sec ±1.19% (88 runs sampled)
LinkedList.map x 2,744 ops/sec ±0.74% (91 runs sampled)
Fastest is Array.map

n = 200
Vector.find x 1,477,445 ops/sec ±0.89% (92 runs sampled)
Array.find x 766,360 ops/sec ±0.50% (93 runs sampled)
immList.find x 250,283 ops/sec ±1.23% (88 runs sampled)
LinkedList.find x 4,468,503 ops/sec ±0.61% (90 runs sampled)
Fastest is LinkedList.find

n = 10000
Vector.find x 14,431 ops/sec ±0.44% (94 runs sampled)
Array.find x 12,439 ops/sec ±0.46% (94 runs sampled)
immList.find x 2,579 ops/sec ±0.89% (91 runs sampled)
LinkedList.find x 69,975 ops/sec ±0.59% (88 runs sampled)
Fastest is LinkedList.find

n = 200
Vector.ofIterable x 480,029 ops/sec ±1.12% (93 runs sampled)
rawhamt.build from iterable x 26,429 ops/sec ±0.71% (90 runs sampled)
rawhamt.build from array x 27,894 ops/sec ±0.55% (92 runs sampled)
rawhamtBase.build from iterable x 22,424 ops/sec ±4.75% (94 runs sampled)
LinkedList.ofIterable x 133,455 ops/sec ±0.51% (77 runs sampled)
immList.ofIterable x 58,729 ops/sec ±1.21% (88 runs sampled)
Fastest is Vector.ofIterable

n = 10000
Vector.ofIterable x 10,986 ops/sec ±0.57% (93 runs sampled)
rawhamt.build from iterable x 431 ops/sec ±1.78% (85 runs sampled)
rawhamt.build from array x 460 ops/sec ±0.94% (84 runs sampled)
rawhamtBase.build from iterable x 253 ops/sec ±2.18% (83 runs sampled)
LinkedList.ofIterable x 2,503 ops/sec ±0.64% (90 runs sampled)
immList.ofIterable x 931 ops/sec ±0.44% (92 runs sampled)
Fastest is Vector.ofIterable

n = 200
Vector.get(i) x 32,963,291 ops/sec ±0.94% (87 runs sampled)
rawhamt.get(i) x 19,056,307 ops/sec ±0.55% (92 runs sampled)
rawhamtBase.get(i) x 20,816,291 ops/sec ±0.79% (90 runs sampled)
LinkedList.get(i) x 4,014,343 ops/sec ±0.55% (91 runs sampled)
Array.get(i) x 61,233,317 ops/sec ±0.78% (88 runs sampled)
immList.get(i) x 29,877,944 ops/sec ±0.52% (90 runs sampled)
Fastest is Array.get(i)

n = 10000
Vector.get(i) x 24,977,391 ops/sec ±2.03% (85 runs sampled)
rawhamt.get(i) x 14,568,232 ops/sec ±0.60% (90 runs sampled)
rawhamtBase.get(i) x 17,235,539 ops/sec ±1.01% (90 runs sampled)
LinkedList.get(i) x 84,729 ops/sec ±0.50% (89 runs sampled)
Array.get(i) x 60,617,527 ops/sec ±0.92% (88 runs sampled)
immList.get(i) x 24,692,501 ops/sec ±0.49% (90 runs sampled)
Fastest is Array.get(i)

n = 200
Vector.flatMap x 11,502 ops/sec ±1.67% (87 runs sampled)
LinkedList.flatMap x 6,714 ops/sec ±0.95% (86 runs sampled)
immList.flatMap x 3,226 ops/sec ±1.62% (86 runs sampled)
Fastest is Vector.flatMap

n = 10000
Vector.flatMap x 161 ops/sec ±1.68% (78 runs sampled)
LinkedList.flatMap x 114 ops/sec ±0.87% (71 runs sampled)
immList.flatMap x 69.65 ops/sec ±1.77% (70 runs sampled)
Fastest is Vector.flatMap

n = 200
Vector.reverse x 126,689 ops/sec ±0.71% (90 runs sampled)
Array.reverse x 596,247 ops/sec ±0.56% (90 runs sampled)
immList.reverse x 31,651 ops/sec ±4.11% (78 runs sampled)
LinkedList.reverse x 379,767 ops/sec ±0.65% (55 runs sampled)
Fastest is Array.reverse

n = 10000
Vector.reverse x 1,700 ops/sec ±0.41% (93 runs sampled)
Array.reverse x 12,581 ops/sec ±0.44% (94 runs sampled)
immList.reverse x 571 ops/sec ±1.23% (88 runs sampled)
LinkedList.reverse x 6,588 ops/sec ±1.88% (88 runs sampled)
Fastest is Array.reverse

n = 200
Vector.groupBy x 8,012 ops/sec ±0.90% (84 runs sampled)
LinkedList.groupBy x 6,838 ops/sec ±1.45% (91 runs sampled)
immList.groupBy x 11,772 ops/sec ±3.68% (79 runs sampled)
Fastest is immList.groupBy

n = 10000
Vector.groupBy x 143 ops/sec ±3.12% (78 runs sampled)
LinkedList.groupBy x 143 ops/sec ±1.98% (76 runs sampled)
immList.groupBy x 288 ops/sec ±2.70% (83 runs sampled)
Fastest is immList.groupBy

n = 200
Vector.append x 13,957 ops/sec ±0.90% (93 runs sampled)
Array.push x 949,703 ops/sec ±0.79% (90 runs sampled)
immList.push x 10,227 ops/sec ±1.14% (89 runs sampled)
LinkedList.append x 3,246 ops/sec ±0.99% (92 runs sampled)
Fastest is Array.push

n = 10000
Vector.append x 131 ops/sec ±1.37% (81 runs sampled)
Array.push x 18,378 ops/sec ±0.42% (93 runs sampled)
immList.push x 199 ops/sec ±0.91% (82 runs sampled)
LinkedList.append: 
Fastest is Array.push

n = 200
Vector.appendAll x 84,605 ops/sec ±0.61% (93 runs sampled)
Array.appendAll x 1,065,517 ops/sec ±0.75% (92 runs sampled)
immList.appendAll x 17,053 ops/sec ±1.92% (88 runs sampled)
LinkedList.appendAll x 48,709 ops/sec ±1.03% (87 runs sampled)
Fastest is Array.appendAll

n = 10000
Vector.appendAll x 1,461 ops/sec ±0.79% (92 runs sampled)
Array.appendAll x 29,147 ops/sec ±0.46% (93 runs sampled)
immList.appendAll x 239 ops/sec ±0.94% (84 runs sampled)
LinkedList.appendAll x 780 ops/sec ±0.57% (91 runs sampled)
Fastest is Array.appendAll

n = 200
Vector.prependAll x 44,384 ops/sec ±0.57% (90 runs sampled)
Array.prependAll x 1,056,530 ops/sec ±1.12% (88 runs sampled)
LinkedList.prependAll x 70,090 ops/sec ±0.73% (89 runs sampled)
Fastest is Array.prependAll

n = 10000
Vector.prependAll x 720 ops/sec ±1.04% (89 runs sampled)
Array.prependAll x 29,029 ops/sec ±0.56% (94 runs sampled)
LinkedList.prependAll x 1,210 ops/sec ±1.00% (85 runs sampled)
Fastest is Array.prependAll

n = 200
Vector.foldLeft x 238,213 ops/sec ±0.45% (91 runs sampled)
Array.foldLeft x 349,944 ops/sec ±0.69% (92 runs sampled)
immList.foldLeft x 123,599 ops/sec ±0.51% (92 runs sampled)
LinkedList.foldLeft x 238,026 ops/sec ±1.06% (90 runs sampled)
Fastest is Array.foldLeft

n = 10000
Vector.foldLeft x 5,040 ops/sec ±0.94% (89 runs sampled)
Array.foldLeft x 7,304 ops/sec ±0.52% (91 runs sampled)
immList.foldLeft x 1,639 ops/sec ±0.95% (91 runs sampled)
LinkedList.foldLeft x 5,109 ops/sec ±0.94% (91 runs sampled)
Fastest is Array.foldLeft

n = 200
Vector.foldRight x 646,338 ops/sec ±0.67% (91 runs sampled)
immList.foldRight x 122,892 ops/sec ±0.49% (91 runs sampled)
LinkedList.foldRight x 644,689 ops/sec ±1.01% (89 runs sampled)
Fastest is Vector.foldRight,LinkedList.foldRight

n = 10000
Vector.foldRight x 8,632 ops/sec ±0.97% (94 runs sampled)
immList.foldRight x 1,625 ops/sec ±0.96% (91 runs sampled)
LinkedList.foldRight x 8,588 ops/sec ±0.58% (93 runs sampled)
Fastest is Vector.foldRight

n = 200
HashSet.ofIterable x 8,972 ops/sec ±5.27% (89 runs sampled)
immSet x 19,374 ops/sec ±2.04% (85 runs sampled)
Fastest is immSet

n = 10000
HashSet.ofIterable x 184 ops/sec ±2.24% (78 runs sampled)
immSet x 458 ops/sec ±1.65% (90 runs sampled)
Fastest is immSet

n = 200
HashSet.ofIterable (from vector) x 10,065 ops/sec ±3.48% (90 runs sampled)
immSet (from vector) x 20,422 ops/sec ±1.35% (86 runs sampled)
Fastest is immSet (from vector)

n = 10000
HashSet.ofIterable (from vector) x 200 ops/sec ±0.62% (82 runs sampled)
immSet (from vector) x 389 ops/sec ±1.18% (86 runs sampled)
Fastest is immSet (from vector)

n = 200
HashSet.contains x 8,651,035 ops/sec ±0.58% (91 runs sampled)
immSet.contains x 8,903,221 ops/sec ±0.70% (92 runs sampled)
Fastest is immSet.contains

n = 10000
HashSet.contains x 6,472,823 ops/sec ±1.15% (90 runs sampled)
immSet.contains x 6,238,117 ops/sec ±0.53% (92 runs sampled)
Fastest is HashSet.contains

n = 200
HashSet.filter x 31,119 ops/sec ±1.50% (88 runs sampled)
immSet.filter x 17,816 ops/sec ±6.67% (49 runs sampled)
Fastest is HashSet.filter

n = 10000
HashSet.filter x 526 ops/sec ±0.91% (88 runs sampled)
immSet.filter x 716 ops/sec ±9.83% (75 runs sampled)
Fastest is immSet.filter

n = 200
HashMap.ofIterable x 8,317 ops/sec ±7.59% (76 runs sampled)
immMap x 16,826 ops/sec ±0.73% (90 runs sampled)
Fastest is immMap

n = 10000
HashMap.ofIterable x 146 ops/sec ±5.98% (70 runs sampled)
immMap x 263 ops/sec ±1.84% (86 runs sampled)
Fastest is immMap

n = 200
HashMap.ofIterable (from vector) x 9,093 ops/sec ±0.60% (90 runs sampled)
immMap (from vector) x 13,153 ops/sec ±1.59% (83 runs sampled)
Fastest is immMap (from vector)

n = 10000
HashMap.ofIterable (from vector) x 146 ops/sec ±0.97% (80 runs sampled)
immMap (from vector) x 211 ops/sec ±0.68% (81 runs sampled)
Fastest is immMap (from vector)

n = 200
HashMap.get x 7,232,183 ops/sec ±1.61% (91 runs sampled)
immMap.get x 7,376,060 ops/sec ±0.57% (93 runs sampled)
Fastest is immMap.get

n = 10000
HashMap.get x 4,195,747 ops/sec ±2.03% (88 runs sampled)
immMap.get x 3,817,889 ops/sec ±0.68% (90 runs sampled)
Fastest is HashMap.get

n = 200
HashMap.filter x 21,823 ops/sec ±1.26% (91 runs sampled)
immMap.filter x 16,317 ops/sec ±6.28% (53 runs sampled)
Fastest is HashMap.filter

n = 10000
HashMap.filter x 358 ops/sec ±1.32% (88 runs sampled)
immMap.filter x 293 ops/sec ±4.77% (49 runs sampled)
Fastest is HashMap.filter
```