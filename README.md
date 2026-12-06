# Review Moderation Bot: Pipes-and-Filters vs Blackboard

A mock review-moderation bot written in Java and built twice on the same set of reusable components, once as a Pipes-and-Filters pipeline and once as a multi-threaded Blackboard system, to compare the two architectural styles.

## What I built

- **A shared `Filter` interface** (`apply(Review)`, `getPriority()`) and six components that implement it, used unchanged by both architectures:
  - `CheckBuyers`: flags the review for deletion if the user is not in a hard-coded buyers map for that product.
  - `CheckProfanities`: flags the review if the text contains `@#$%`.
  - `PropagandaDetection`: flags the review if the text contains `propaganda`.
  - `LinksFilter`: flags the review if the text contains `http`.
  - `Resize`: lowercases the attachment string (mock image resize).
  - `SentimentDetection`: counts uppercase and lowercase letters and appends ` +` (more uppercase), ` -` (more lowercase) or ` =` (equal) to the text.
- **A `Review` model** that holds the four fields and a `toBeDeleted` flag. Eliminator components only set the flag, so the controller decides what happens to rejected reviews.
- **Ordering by priority.** Eliminators and `SentimentDetection` have priority 0 and `Resize` has priority 1.
- **Pipes-and-Filters controller** (`NonConcurentSerialPipesAndFilter`): sorts the registered filters by priority, sends each review through every filter in that order, and removes reviews flagged for deletion from the list.
- **Blackboard controller** (`NonConcurentBlackBoardController`, with `Blackboard`, `BlackBoardItem` and `BlackBoardService`):
  - The blackboard wraps each review in a `BlackBoardItem` that records which knowledge sources have signed it and how many signatures it needs, which is one per registered source.
  - Each knowledge source runs as its own thread (`BlackBoardService`). It repeatedly scans the blackboard, marks an item unavailable while it works on it, applies its filter to any item it has not signed yet, then adds its signature.
  - When an item has every signature, the source that signed last pushes an event onto a shared `LinkedBlockingQueue`. A consumer thread counts these events, and the controller stops all services once the count reaches its target.
- **Entry point** `Config.main`: reads `src/files/input.txt` (one `user, product, text, attachment` line per review), runs the Pipes-and-Filters pipeline on it, passes the result through the Blackboard controller and writes the final list to `src/files/output.txt`.
- **Input generator** `generateMessages.py`: writes N random reviews to `input.txt`. It only keeps reviews whose user is in its own buyers map.

## Pipes-and-Filters vs Blackboard

| | Pipes-and-Filters | Blackboard |
|---|---|---|
| Structure | A list of filters that the controller runs in sequence on each review. | Shared data store, with one thread per knowledge source working on it. |
| Control flow | Centralised and deterministic. The controller sets the order by sorting on priority. | Decentralised. Each source picks the next unsigned, available item it finds, so it does not use priority to decide the order. |
| Rejected reviews | Removed from the list during the pipeline run. | Only flagged. The controller returns the full review list. |
| Adding a component | Call `addFilter(filter)` and choose a priority. | Call `addFilter(filter, name)`. The required signature count updates automatically. |
| Completion | The run ends after the last review leaves the pipeline. | The controller counts fully signed items until it reaches a fixed target of 1000. |

Both controllers take the same component instances, so assembling a different client configuration only means changing which `addFilter` calls appear in `Config.main`. Some alternative configurations are already present there as commented-out lines.

## Run

The Java sources are inside `TEMA1_JAVA-20251201T130318Z-1-001.zip`. You need a JDK (the code uses `List.of`, so Java 9 or later).

```bash
unzip TEMA1_JAVA-20251201T130318Z-1-001.zip
cd TEMA1_JAVA
javac -d bin -sourcepath src src/Config.java
java -cp bin Config        # reads src/files/input.txt, writes src/files/output.txt
```

Run `Config` from inside `TEMA1_JAVA`, because it resolves the input and output files relative to the working directory. The Blackboard controller waits for 1000 completed items, so the input it receives must contain at least 1000 reviews.

To generate a new input file with Python 3 (the script prompts for the number of reviews):

```bash
python3 generateMessages.py   # writes input.txt to the current directory
```

## Project layout

```
generateMessages.py                      random review generator (Python)
TEMA1_JAVA-20251201T130318Z-1-001.zip    Java implementation
  TEMA1_JAVA/src/Config.java             entry point; assembles both systems
  TEMA1_JAVA/src/components/             the six Filter components
  TEMA1_JAVA/src/controllers/            Pipes-and-Filters and Blackboard controllers
  TEMA1_JAVA/src/misc/                   Review, Filter, Blackboard, BlackBoardItem, BlackBoardService
  TEMA1_JAVA/src/files/                  input.txt, input2.txt, output.txt
```

## Original assignment

# DenseMatrixMultiplication
Implementation of an optimal multiplication of matrixes which will provide the best speedup and used resources 


# Assignment2 - Variant: Matrix Multiplication

## Cerințe pentru finalizare

This variant has a maximum number of 30 points.

### Problem description

In this assignment, you will provide several implementations of matrix multiplication algorithms, both serial and parallel versions, and analyze their performance. This assignment continues the discussion about matrix multiplication started in **Lecture DenseMatrix.pdf**.

First, explore several options for different implementations of square matrix multiplications, resulting from the possible permutations in the order in which multiplication loops `i`, `j`, `k` are performed.

Implement matrix multiplication variants corresponding to all 6 permutations of `(i,j,k)`:
- `i-j-k`
- `i-k-j`
- `j-i-k`
- `j-k-i`
- `k-i-j`
- `k-j-i`

The variants corresponding to `i-j-k` and `i-k-j` have been discussed in **Lecture** and their implementation given in `omp_matrix_mult.c`. Additional reading: [why-loops-do-matter-a-story-of-matrix-multiplication]([https://example.com](https://medium.com/@Styp/why-loops-do-matter-a-story-of-matrix-multiplication-cache-access-patterns-and-java-859111845c25))

For all 6 algorithms, implement serial version and parallel version using OpenMP (first two variants are already given in `omp_matrix_mult.c`). Determine which version has the best serial time and which version has the best parallel time.

Implement also the blocked matrix multiplication algorithm as suggested in **Lecture DenseMatrix.pdf**. Implement the blocked algorithm in serial and parallel version using OpenMP.

Take into account also the case when the size of the matrix is not evenly divisible by the block size.

Perform experiments to determine which is a good block size for your computer.

Additional reading: [Anatomy of High-Performance Many-Threaded Matrix Multiplication]([https://example.com](https://www.cs.utexas.edu/~flame/pubs/blis3_ipdps14.pdf))

For all algorithms, work with square matrices `N*N`, where size `N` varies between 1000 and 3000.

The matrix values can be generated randomly.

For each algorithm version, validate its result by implementing an automatic comparison with the result produced by the classical `i-j-k` algorithm version.
