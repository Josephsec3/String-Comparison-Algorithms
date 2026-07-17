# String Common Prefix Analyzer (C++)

## 🚀 Overview
This repository contains an efficient C++ solution designed to analyze two strings and determine the length of their exact matching prefix. It utilizes optimized standard input/output streams for fast execution.

## 🛠️ Code Logic
The program reads two strings, `s1` and `s2`, and compares them character by character using a `while` loop:
* It iterates through both strings simultaneously as long as the characters match (`s1[i] == s2[j]`).
* Once a mismatch is found, it calculates the position and outputs the 1-based index where the strings diverge.

## 📈 Performance Optimization
The solution includes the following optimizations for competitive programming and fast I/O operations:
```cpp
ios_base::sync_with_stdio(false);
cin.tie(nullptr);
