## The problem and short overview

Papyrus is an overly simplified language. In _most_ cases Papyrus is sufficient for a modder's needs. But, when you might realize Papyrus is not powerful enough for your needs when a single Papyrus script's property declaration don't even fit on your screen, or when a single Papyrus function makes 80 calls into another function.  JContainers is what you need.

JContainers (JSON Containers or just JC) is intended to store data in a structured, convenient way. For that purpose JC implements basic data structures: arrays and associative containers (dictionaries).

JContainers features:

- Data structures
- Import and export data to and from JSON files
- Path resolving - simplifies access to nested data
- Lua (in progress) - The main purpose is to minimize the amount of cumbersome Papyrus code needed to handle data by moving it into Lua scripts