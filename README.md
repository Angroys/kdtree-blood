# kdtree-blood: a port of the Python library kdtree in Blood

kdtree-blood is an independent port of part of the Python library [kdtree](https://github.com/stefankoegl/kdtree) 1.1.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: finding the nearest points in space. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`create`, `search_knn`, `search_nn`, `search_nn_dist`, `range_search`, `inorder` and the nodes

**Limits:** The tree is built once: no `add`, `remove` or `rebalance`. No own distance or axis functions, and searches start at the root. Distances agree to 15 digits: the original squares with `math.pow`, which rounds the last bit differently in about 1 of 1,000 cases.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/kdtree-blood.git
cd kdtree-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("kdtree")
```

## Tests

3 tests in Blood, and 536 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Nearest of 2,000 points, 100 times | 5.39 | 0.85 | 6.3 times faster |
| 10 nearest of 2,000 points, 100 times | 13.1 | 2.87 | 4.6 times faster |
| Build a tree of 2,000 points | 7.59 | 1.58 | 4.8 times faster |
| Build a tree of 5 points and search once | 0.0278 | 0.0141 | 2.0 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can kdtree-blood replace the Python library kdtree?

Only for the part it covers: `create`, `search_knn`, `search_nn`, `search_nn_dist`, `range_search`, `inorder` and the nodes. The tree is built once: no `add`, `remove` or `rebalance`. No own distance or axis functions, and searches start at the root. Distances agree to 15 digits: the original squares with `math.pow`, which rounds the last bit differently in about 1 of 1,000 cases. For input it does not cover it stops with an error. You build it yourself, and importing kdtree still loads the original.

### Is kdtree-blood faster than kdtree?

In the main task (Nearest of 2,000 points, 100 times) this project measured 5.39 ms for the original and 0.85 ms for the Blood version, which is 6.3 times faster. No measured task was slower.

### Does kdtree-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under ISC, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
