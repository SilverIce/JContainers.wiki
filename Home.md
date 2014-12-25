## What is JContainers?

JContainers (JSON Containers or just JC) is data structures framework for Skyrim, an SKSE plugin. JContainers features:

- Array containers: don't have to care whether you allocated enough big array or not. Just fill it with data (number, text, form or another container), merge arrays together, resize, seek
- Associative containers (maps) - 
- Trees, graphs - any combinations of connections between containers are possible.
- Path resolving - simplifies an access to nested data.
- Export or import a container into or from a JSON file.
- Lua (in progress) - embedded Lua. It's role, purpose is the same as the purpose of SQL.
- Threadsafe - it's safe to modify or read from a container simultaneously from a multiple scripts (threads) and the container will still be in a consistent state.

## The purpose

JC was created to solve the following Papyrus problems:

- No data structures. There is just a stock Papyrus array which is not dynamically resizeable, may contain only single type of item (form, float, integer, string or boolean)
- No associative containers
- No way to build hierarchic data structures (combine data structures)
- CK does not provide a way to create a custom data entries. This issue often turns into huge script files filled with lot of hardcoded data. JC offers JSON files what you can read data from.

## Further reading

- [[Getting-Started]]
- [[Examples]]
