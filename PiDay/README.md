# 🥧 Pi Day

Estimate π with your own code, and see how close you can get. Pi Day is March 14 (3/14).

## Unrolling π

**[Open the notebook](PiDay.ipynb)** or [run it in Colab](https://colab.research.google.com/github/SumuduTennakoon/ComputingIsFun/blob/master/PiDay/PiDay.ipynb).

| Part | What you do | What you learn |
|---|---|---|
| 1. Gregory-Leibniz series | Add up a long series that slowly approaches π, in three ways: a loop, NumPy, and Numba | Error, convergence, and why some code runs faster |
| 2. Monte Carlo estimation | Drop random points on a square and count how many land inside the circle | Random sampling, and how more points reduce the error |

You should know Python loops and functions. The notebook uses some math notation.

## How to run it on your computer

```
pip install notebook numpy matplotlib sympy numba
jupyter notebook
```

Section 1.4 adds up to one billion terms, so it can take a while. To make it faster, remove the largest values of `N`.

## Other files

- [OneMillionDigitsOfPi.txt](OneMillionDigitsOfPi.txt): one million digits of π to explore. The notebook does not need it.
- [PiDay.html](PiDay.html): the 2018 version, saved as a web page. Download it to view it.

## AI assistance

The ideas and concepts are mine. [Microsoft Copilot](https://copilot.microsoft.com) helped write and improve the text and Python code of the current notebook.

## Author and license

Sumudu Tennakoon, PhD | [www.datasciencefoundations.com](https://www.datasciencefoundations.com)

**Code:** [MIT](../LICENSE). **Text and images:** [CC BY-NC-SA 4.0](../LICENSE-CONTENT.md).

[Back to all topics](../README.md)
