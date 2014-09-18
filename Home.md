## The problem and short overview

Papyrus is an overly simplified language. In _most_ cases Papyrus is sufficient for a modder's needs. However, there are some advanced scripting situations that are extremely challenging in Papyrus. For example, you might find yourself with so many property declarations in a single Papyrus script that they won't all fit on your screen or most of the script's contents are occupied by a data. In cases like these, JContainers makes things much easier by giving you basic data structures.

JContainers (JSON Containers or just JC) is intended to store data in a structured, convenient way. For that purpose JC implements basic data structures: arrays and associative containers (dictionaries).

JContainers features:

- Data structures
- Import and export data to and from JSON files
- Path resolving - simplifies access to nested data
- Lua (in progress) - The main purpose is to minimize the amount of cumbersome Papyrus code needed to handle data by moving it into Lua scripts