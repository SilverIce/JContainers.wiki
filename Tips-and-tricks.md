###Draft page

- Use Sublime Text editor
- Prefix JC object's identifiers with `j` keyword
- If it's possible, avoid construction of lots of temporary objects inside of a loop, try re-use. Example below creates 2000 of JArray instances, each instance will exist for ten seconds:

 ```lua
 int i = 0
 while i < 2000
   int jlist = JArray.object()
   ...
 endwhile
 ```
 Example of re-use:
 ```lua
 int jlist = JArray.object()
 int i = 0
 while i < 2000
   JValue.clear(jlist)
   ...
 endwhile
 ```
 Either it's design pitfall (well, alternative way would reduce default object's lifetime which may break backward compatibility or introduce new function capable to force system destroy an object or leave everything as it is).
 