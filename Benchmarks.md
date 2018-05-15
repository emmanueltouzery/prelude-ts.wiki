
> prelude.ts@0.5.0 benchmarks /home/emmanuel/home/prelude.ts
> tsc && node ./dist/benchmarks/bench.js

```
immList, immSet are the immutablejs list,set... https://facebook.github.io/immutable-js/
node version: v8.9.0

n = 200
Vector.toArray x 748,884 ops/sec ±0.74% (89 runs sampled)
LinkedList.toArray x 921,852 ops/sec ±0.49% (93 runs sampled)
immList.toArray x 156,081 ops/sec ±0.98% (90 runs sampled)
Fastest is LinkedList.toArray

n = 10000
Vector.toArray x 10,875 ops/sec ±0.35% (93 runs sampled)
LinkedList.toArray x 17,262 ops/sec ±0.94% (91 runs sampled)
immList.toArray x 1,939 ops/sec ±0.44% (92 runs sampled)
Fastest is LinkedList.toArray

n = 200
Vector.take x 1,512,925 ops/sec ±0.84% (92 runs sampled)
Array.slice x 826,397 ops/sec ±0.44% (91 runs sampled)
immList.take x 763,654 ops/sec ±0.96% (90 runs sampled)
LinkedList.take x 206,996 ops/sec ±1.23% (45 runs sampled)
Fastest is Vector.take

n = 10000
Vector.take x 1,036,254 ops/sec ±1.01% (92 runs sampled)
Array.slice x 21,006 ops/sec ±0.38% (95 runs sampled)
immList.take x 508,254 ops/sec ±0.29% (91 runs sampled)
LinkedList.take x 3,900 ops/sec ±1.58% (92 runs sampled)
Fastest is Vector.take

n = 200
Vector.filter x 209,134 ops/sec ±0.37% (92 runs sampled)
Array.filter x 218,301 ops/sec ±0.87% (93 runs sampled)
immList.filter x 27,572 ops/sec ±3.06% (80 runs sampled)
LinkedList.filter x 228,009 ops/sec ±7.59% (87 runs sampled)
Fastest is Array.filter

n = 10000
Vector.filter x 2,575 ops/sec ±0.50% (95 runs sampled)
Array.filter x 4,158 ops/sec ±0.84% (94 runs sampled)
immList.filter x 617 ops/sec ±0.56% (89 runs sampled)
LinkedList.filter x 4,915 ops/sec ±1.84% (90 runs sampled)
Fastest is LinkedList.filter

n = 200
Vector.map x 131,641 ops/sec ±0.77% (94 runs sampled)
Array.map x 309,751 ops/sec ±0.97% (91 runs sampled)
immList.map x 31,791 ops/sec ±3.88% (77 runs sampled)
LinkedList.map x 116,937 ops/sec ±1.09% (72 runs sampled)
Fastest is Array.map

n = 10000
Vector.map x 1,769 ops/sec ±0.78% (91 runs sampled)
Array.map x 6,522 ops/sec ±1.05% (92 runs sampled)
immList.map x 575 ops/sec ±0.67% (90 runs sampled)
LinkedList.map x 2,818 ops/sec ±1.62% (91 runs sampled)
Fastest is Array.map

n = 200
Vector.find x 3,002,354 ops/sec ±0.68% (94 runs sampled)
Array.find x 1,282,421 ops/sec ±1.12% (90 runs sampled)
immList.find x 406,629 ops/sec ±0.76% (93 runs sampled)
LinkedList.find x 6,655,639 ops/sec ±0.81% (92 runs sampled)
Fastest is LinkedList.find

n = 10000
Vector.find x 1,253,783 ops/sec ±0.25% (93 runs sampled)
Array.find x 772,034 ops/sec ±1.00% (88 runs sampled)
immList.find x 161,485 ops/sec ±0.70% (91 runs sampled)
LinkedList.find x 4,656,888 ops/sec ±0.84% (94 runs sampled)
Fastest is LinkedList.find

n = 200
Vector.ofIterable x 378,723 ops/sec ±0.62% (94 runs sampled)
rawhamt.build from iterable x 26,962 ops/sec ±2.00% (84 runs sampled)
rawhamt.build from array x 29,096 ops/sec ±0.69% (90 runs sampled)
rawhamtBase.build from iterable x 23,252 ops/sec ±2.23% (92 runs sampled)
LinkedList.ofIterable x 136,697 ops/sec ±0.60% (65 runs sampled)
immList.ofIterable x 60,595 ops/sec ±0.78% (87 runs sampled)
Fastest is Vector.ofIterable

n = 10000
Vector.ofIterable x 8,075 ops/sec ±1.11% (94 runs sampled)
rawhamt.build from iterable x 444 ops/sec ±1.18% (86 runs sampled)
rawhamt.build from array x 480 ops/sec ±1.69% (82 runs sampled)
rawhamtBase.build from iterable x 258 ops/sec ±1.19% (84 runs sampled)
LinkedList.ofIterable x 2,507 ops/sec ±1.22% (91 runs sampled)
immList.ofIterable x 925 ops/sec ±1.50% (92 runs sampled)
Fastest is Vector.ofIterable

n = 200
Vector.get(i) x 32,385,752 ops/sec ±0.68% (87 runs sampled)
rawhamt.get(i) x 19,654,680 ops/sec ±1.21% (90 runs sampled)
rawhamtBase.get(i) x 21,228,686 ops/sec ±0.58% (85 runs sampled)
LinkedList.get(i) x 3,993,960 ops/sec ±0.92% (95 runs sampled)
Array.get(i) x 64,349,339 ops/sec ±0.37% (88 runs sampled)
immList.get(i) x 29,311,745 ops/sec ±0.99% (87 runs sampled)
Fastest is Array.get(i)

n = 10000
Vector.get(i) x 28,359,323 ops/sec ±0.65% (90 runs sampled)
rawhamt.get(i) x 16,413,359 ops/sec ±1.02% (89 runs sampled)
rawhamtBase.get(i) x 17,833,492 ops/sec ±0.38% (86 runs sampled)
LinkedList.get(i) x 87,309 ops/sec ±0.42% (94 runs sampled)
Array.get(i) x 64,467,777 ops/sec ±0.39% (91 runs sampled)
immList.get(i) x 24,182,438 ops/sec ±1.30% (88 runs sampled)
Fastest is Array.get(i)

n = 200
Vector.flatMap x 12,486 ops/sec ±0.75% (89 runs sampled)
LinkedList.flatMap x 6,511 ops/sec ±1.59% (88 runs sampled)
immList.flatMap x 3,133 ops/sec ±2.04% (88 runs sampled)
Fastest is Vector.flatMap

n = 10000
Vector.flatMap x 206 ops/sec ±0.71% (84 runs sampled)
LinkedList.flatMap x 109 ops/sec ±1.45% (75 runs sampled)
immList.flatMap x 72.77 ops/sec ±0.68% (73 runs sampled)
Fastest is Vector.flatMap

n = 200
Vector.reverse x 134,276 ops/sec ±1.05% (90 runs sampled)
Array.reverse x 614,255 ops/sec ±0.27% (90 runs sampled)
immList.reverse x 33,215 ops/sec ±3.86% (78 runs sampled)
LinkedList.reverse x 600,531 ops/sec ±15.08% (88 runs sampled)
Fastest is Array.reverse

n = 10000
Vector.reverse x 1,842 ops/sec ±0.39% (93 runs sampled)
Array.reverse x 12,705 ops/sec ±0.43% (92 runs sampled)
immList.reverse x 537 ops/sec ±0.46% (90 runs sampled)
LinkedList.reverse x 16,021 ops/sec ±1.36% (91 runs sampled)
Fastest is LinkedList.reverse

n = 200
Vector.groupBy x 8,294 ops/sec ±0.87% (88 runs sampled)
LinkedList.groupBy x 8,265 ops/sec ±2.02% (85 runs sampled)
immList.groupBy x 9,071 ops/sec ±3.20% (82 runs sampled)
Fastest is immList.groupBy

n = 10000
Vector.groupBy x 153 ops/sec ±0.86% (76 runs sampled)
LinkedList.groupBy x 171 ops/sec ±2.56% (80 runs sampled)
immList.groupBy x 209 ops/sec ±1.15% (85 runs sampled)
Fastest is immList.groupBy

n = 200
Vector.append x 11,217 ops/sec ±0.70% (94 runs sampled)
Array.push x 969,293 ops/sec ±0.71% (93 runs sampled)
immList.push x 9,854 ops/sec ±1.24% (90 runs sampled)
LinkedList.append x 3,773 ops/sec ±0.79% (94 runs sampled)
Fastest is Array.push

n = 10000
Vector.append x 112 ops/sec ±0.94% (79 runs sampled)
Array.push x 18,596 ops/sec ±0.76% (93 runs sampled)
immList.push x 189 ops/sec ±1.67% (73 runs sampled)
LinkedList.append: 
Fastest is Array.push

n = 200
Vector.appendAll x 18,182 ops/sec ±1.39% (93 runs sampled)
Array.appendAll x 458,748 ops/sec ±0.99% (94 runs sampled)
immList.appendAll x 21,954 ops/sec ±0.38% (93 runs sampled)
LinkedList.appendAll x 39,836 ops/sec ±1.02% (91 runs sampled)
Fastest is Array.appendAll

n = 10000
Vector.appendAll x 1,247 ops/sec ±10.81% (91 runs sampled)
Array.appendAll x 10,481 ops/sec ±0.85% (95 runs sampled)
immList.appendAll x 403 ops/sec ±0.54% (90 runs sampled)
LinkedList.appendAll x 648 ops/sec ±0.92% (90 runs sampled)
Fastest is Array.appendAll

n = 200
Vector.prependAll x 43,606 ops/sec ±0.56% (94 runs sampled)
Array.prependAll x 453,968 ops/sec ±0.77% (92 runs sampled)
LinkedList.prependAll x 60,883 ops/sec ±1.27% (89 runs sampled)
Fastest is Array.prependAll

n = 10000
Vector.prependAll x 751 ops/sec ±0.34% (91 runs sampled)
Array.prependAll x 10,493 ops/sec ±0.92% (95 runs sampled)
LinkedList.prependAll x 1,070 ops/sec ±2.03% (88 runs sampled)
Fastest is Array.prependAll

n = 200
Vector.foldLeft x 971,909 ops/sec ±0.75% (92 runs sampled)
Array.foldLeft x 358,252 ops/sec ±0.52% (90 runs sampled)
immList.foldLeft x 124,626 ops/sec ±1.11% (91 runs sampled)
LinkedList.foldLeft x 982,814 ops/sec ±0.41% (94 runs sampled)
Fastest is LinkedList.foldLeft

n = 10000
Vector.foldLeft x 13,092 ops/sec ±0.53% (95 runs sampled)
Array.foldLeft x 7,528 ops/sec ±0.32% (93 runs sampled)
immList.foldLeft x 1,663 ops/sec ±1.14% (92 runs sampled)
LinkedList.foldLeft x 12,992 ops/sec ±0.60% (95 runs sampled)
Fastest is Vector.foldLeft,LinkedList.foldLeft

n = 200
Vector.foldRight x 919,019 ops/sec ±0.87% (92 runs sampled)
immList.foldRight x 124,581 ops/sec ±0.49% (94 runs sampled)
LinkedList.foldRight x 926,833 ops/sec ±0.32% (94 runs sampled)
Fastest is LinkedList.foldRight,Vector.foldRight

n = 10000
Vector.foldRight x 12,636 ops/sec ±0.22% (95 runs sampled)
immList.foldRight x 1,647 ops/sec ±1.05% (94 runs sampled)
LinkedList.foldRight x 12,583 ops/sec ±0.39% (95 runs sampled)
Fastest is Vector.foldRight

n = 200
HashSet.ofIterable x 7,217 ops/sec ±3.29% (90 runs sampled)
immSet x 20,223 ops/sec ±2.59% (85 runs sampled)
Fastest is immSet

n = 10000
HashSet.ofIterable x 153 ops/sec ±0.70% (76 runs sampled)
immSet x 474 ops/sec ±2.06% (89 runs sampled)
Fastest is immSet

n = 200
HashSet.ofIterable (from vector) x 9,297 ops/sec ±2.76% (86 runs sampled)
immSet (from vector) x 21,222 ops/sec ±1.58% (89 runs sampled)
Fastest is immSet (from vector)

n = 10000
HashSet.ofIterable (from vector) x 188 ops/sec ±0.58% (84 runs sampled)
immSet (from vector) x 401 ops/sec ±1.09% (89 runs sampled)
Fastest is immSet (from vector)

n = 200
HashSet.contains x 8,498,457 ops/sec ±0.34% (93 runs sampled)
immSet.contains x 9,601,163 ops/sec ±0.97% (93 runs sampled)
Fastest is immSet.contains

n = 10000
HashSet.contains x 7,081,249 ops/sec ±0.92% (95 runs sampled)
immSet.contains x 6,462,430 ops/sec ±0.74% (94 runs sampled)
Fastest is HashSet.contains

n = 200
HashSet.filter x 29,220 ops/sec ±0.46% (90 runs sampled)
immSet.filter x 17,081 ops/sec ±6.41% (48 runs sampled)
Fastest is HashSet.filter

n = 10000
HashSet.filter x 525 ops/sec ±1.10% (88 runs sampled)
immSet.filter x 396 ops/sec ±7.86% (40 runs sampled)
Fastest is HashSet.filter

n = 200
HashMap.ofIterable x 10,757 ops/sec ±1.23% (91 runs sampled)
immMap x 17,542 ops/sec ±1.53% (87 runs sampled)
Fastest is immMap

n = 10000
HashMap.ofIterable x 169 ops/sec ±0.38% (82 runs sampled)
immMap x 278 ops/sec ±2.56% (85 runs sampled)
Fastest is immMap

n = 200
HashMap.ofIterable (from vector) x 9,548 ops/sec ±0.48% (93 runs sampled)
immMap (from vector) x 13,663 ops/sec ±1.75% (85 runs sampled)
Fastest is immMap (from vector)

n = 10000
HashMap.ofIterable (from vector) x 150 ops/sec ±0.65% (76 runs sampled)
immMap (from vector) x 234 ops/sec ±0.36% (88 runs sampled)
Fastest is immMap (from vector)

n = 200
HashMap.get x 7,426,901 ops/sec ±0.89% (92 runs sampled)
immMap.get x 7,194,127 ops/sec ±0.43% (90 runs sampled)
Fastest is HashMap.get

n = 10000
HashMap.get x 4,205,941 ops/sec ±1.07% (89 runs sampled)
immMap.get x 4,203,499 ops/sec ±0.35% (95 runs sampled)
Fastest is immMap.get

n = 200
HashMap.filter x 20,988 ops/sec ±1.61% (91 runs sampled)
immMap.filter x 15,635 ops/sec ±5.54% (52 runs sampled)
Fastest is HashMap.filter

n = 10000
HashMap.filter x 370 ops/sec ±1.88% (86 runs sampled)
immMap.filter x 613 ops/sec ±0.39% (90 runs sampled)
Fastest is immMap.filter

```