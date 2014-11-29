## What is JContainers?

JContainers (JSON Containers or just JC) is data structures framework for Skyrim, an SKSE plugin. JContainers features:

- Data structures
- Import and export data to and from JSON files
- Path resolving - simplifies access to nested data
- Lua (in progress) - The main purpose is to minimize the amount of cumbersome Papyrus code needed to handle data by moving it into Lua scripts

## The problem and short overview

- No data structures. Stock array size is not dynamically resizeable, size limited by 128 items.

Papyrus is an overly simplified language. In _most_ cases Papyrus is sufficient for a modder's needs. In other cases in a result of this simpleness you may get a script containing more data (texts, numbers) than a code. Some may find useful ability to share data between sa
