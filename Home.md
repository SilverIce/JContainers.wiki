## The problem and short overview

Papyrus is an overly simplified language. In _most_ cases Papyrus is sufficient for a modder's needs. However, there are some advanced scripting situations that are extremely challenging in Papyrus.  For example, you might find yourself with so many property declarations in a single Papyrus script that they won't all fit on your screen, or you might have 80 calls into another function in a single Papyurs function.  In cases like these, JContainers is what you need.  Jcontainers makes these situations much easier by giving you basic data structures that you can store and retrieve in JSON files.  However, it isn't a good idea for every modder to make use of JContainers.  Although JContainers makes many things easier, it also requires care on the part of the modder to prevent memory and save file bloat by managing the objects you store.  

JContainers (JSON Containers or just JC) is intended to store data in a structured, convenient way. For that purpose JC implements basic data structures: arrays and associative containers (dictionaries).

JContainers features:

- Data structures
- Import and export data to and from JSON files
- Path resolving - simplifies access to nested data
- Lua (in progress) - The main purpose is to minimize the amount of cumbersome Papyrus code needed to handle data by moving it into Lua scripts