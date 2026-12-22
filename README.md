<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg"><img src="assets/banner-light.svg" alt="Competitive programming by Odminbey. Three highlighted segment tree nodes sum to 15." width="100%"></picture>

I’m [Nazarbek Baltabaev](https://github.com/archon1999), [Odminbey on Codeforces](https://codeforces.com/profile/Odminbey). Here are **20 C++ templates** I use for programming contests, with two examples you can run.

[Templates](#template-library) · [Range sums](#range-sums) · [Disjoint sets](#disjoint-sets) · [Results](#selected-results) · [Contests I helped organize](#contests-i-helped-organize)

## Template library

| Topic | Templates |
| --- | --- |
| Foundations | [Base solution](templates/solution.cpp) · [Bit operations](templates/bitwise.cpp) · [Three-value structure](templates/triple.cpp) |
| Disjoint sets | [DSU](templates/dsu.cpp) |
| Range queries | [Fenwick tree](templates/fenwick.cpp) · [Segment tree](templates/segment_tree.cpp) · [Sparse table](templates/sparce_table.cpp) · [Mo's algorithm](templates/mo.cpp) |
| Trees | [Binary search tree](templates/bst.cpp) · [Lowest common ancestor](templates/lca.cpp) · [Treap by key](templates/treap_1.cpp) · [Implicit treap](templates/treap_2.cpp) |
| Strings | [String hashing](templates/str_comparator.cpp) · [Suffix array](templates/suffix_array.cpp) · [Aho–Corasick](templates/trie.cpp) · [Trie](templates/trie_bor.cpp) |
| Number theory | [Modular arithmetic](templates/modular.cpp) · [Number theory helpers](templates/number.cpp) · [Factorization](templates/nt.cpp) |
| Sequences | [List](templates/list.cpp) |

Some files contain a full program. For a snippet, copy the relevant structure into your solution with the headers and constants it needs.

## Range sums

The banner shows the tree built by [segment_tree.cpp](templates/segment_tree.cpp) after two range updates. The program starts with `n` zeros and reads `q` operations. It uses zero-based indices. The right endpoint is **excluded**.

- `1 l r x` adds `x` to every element in `[l, r)`.
- `2 l r` prints the sum over `[l, r)`.

Run this from the repository root with GNU C++17 on x86 with AVX support.

```sh
g++ -std=c++17 -O2 templates/segment_tree.cpp -o segment
./segment <<'EOF'
8 4
1 0 4 3
1 2 6 2
2 1 5
2 0 8
EOF
```

The updates leave `[3, 3, 5, 5, 2, 2, 0, 0]`. The first query covers indices 1 through 4. The three highlighted nodes give `3 + 10 + 2 = 15`. The second query reads the root, `20`.

For point updates, [fenwick.cpp](templates/fenwick.cpp) is shorter. Its `get(l, r)` **includes** the right endpoint, so the equivalent first query is `get(1, 4)`.

## Disjoint sets

Save this as `example.cpp` in the repository root and compile with `g++ -std=c++17 example.cpp -o example`. Joining 1 with 2 and then 2 with 4 puts three elements in the same set.

```cpp
#include <iostream>
#include <utility>
#include <vector>
using std::swap;
using std::vector;
#include "templates/dsu.cpp"

int main() {
    dsu<int> teams(5);
    teams.join(1, 2);
    teams.join(2, 4);
    std::cout << teams.size(4) << '\n';  // 3
}
```

## Selected results

| Year / season | Competition | Result |
| --- | --- | --- |
| 2025 | [Yandex Cup — Frontend main category](https://new.contest.yandex.com/contests/86107/leaderboard) | **1st place**, 158 points |
| 2024 | [Yandex Cup — Frontend](https://t.me/yandex_cup/125) | **7th in the final** |
| 2023 | Yandex Cup — Frontend | Semifinalist |
| 2019–2020 | [ICPC Uzbekistan & Tajikistan Regional](https://official.contest.yandex.ru/uz2020/contest/23207/standings/) | **1st**, team — TUIT MathX |
| 2020 | [Education Quality Inspectorate — national online competition](https://t.me/uztdi/1065) | **2nd place, student category**, 7 solved |
| 2020 | [IT Park Cup, Division A](https://it-park.uz/ru/itpark/news/pobediteli-chempionata-po-sportivnomu-programmirovaniyu-s-prizovym-fondom-v-30-000) | **2nd place** |
| 2018–2019 | [ICPC Uzbekistan](https://neerc.ifmo.ru/archive/2019/uzbekistan/standings.html) | **2nd**, team — Urgench TUIT #1 |
| 2019 | [RoboCoders, youth category](https://kun.uz/ru/news/2019/02/24/v-uzbekistane-opredelili-pobediteley-finalnogo-tura-konkursa-robocoders-2019) | **1st place** |
| 2017–2018 | [ICPC Uzbekistan Subregional](https://neerc.ifmo.ru/archive/2018/uzbekistan/standings.html) | **1st**, team — TUIT Urgench Branch #1 |

In [Codeforces Round 570](https://codeforces.com/blog/entry/67938), I found **120 successful counterexamples** to other contestants’ submissions. The announcement lists my former handle, `Nazarbek_Baltabaev`, first in the round’s hacking statistics.

<details>
<summary>Codeforces rating history · Master · peak 2157</summary>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/archon1999/archon1999/main/assets/codeforces-dark.svg"><img src="https://raw.githubusercontent.com/archon1999/archon1999/main/assets/codeforces-light.svg" alt="Codeforces rating history for Odminbey" width="100%"></picture>

</details>

## Contests I helped organize

- **[REVO Cup 2026](https://kep.uz/revo-cup-2026)** — I wrote problems for all three rounds and explained the solutions in Uzbek, Russian and English.
- **[REVO Cup 2025](https://kep.uz/revo-cup-2025)** — I co-organized the programming and cybersecurity competitions with REVO Global. We held the final in Urgench.
- **[KEP Junior Algorithmics 2024](https://kep.uz/kep-junior-algorithmics-2024)** — I helped write the final problems and organized two qualifiers and a final in Khorezm for **200+ participants**.

[Event dates, credits and sources](https://github.com/archon1999/engineering-portfolio/blob/main/community/olympiads.md) · [KEP.uz](https://kep.uz/) · [Algorithms in Uzbek](https://cp.uz/) · [My portfolio](https://nazarbek.me/en/)
