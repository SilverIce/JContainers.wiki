In OOP everything in an object or entity. But there is no way to create custom entity in Papyrus. How to outcome that?

It's simpler to show it:

```Papyrus
Scriptname Pet Hidden

import JMap

int function petWithNameAge(string sname, int iage) global
  int jpet = object()
  setName(jpet, sname)
  setInt(jpet, "age", iage)
  setType(jpet, "Pet")
  return jpet
endfuction

string function name(int jpet) global
  return getStr(jpet, "name")
endfunction

function setName(int jpet, string sname) global
  setStr(jpet, "name", sname)
endfunction

function setType(int jpet, string stype) global
  setStr(jpet, "type", stype)
endfunction

string type(int jpet) global
  setStr(jpet, "type", stype)
endfunction

;;;;;;;;

Scriptname Wolf extends Pet Hidden

import JMap
import Pet

int function wolfWithNameAgeColor(string sname, int iage, int icolor) global
  int jpet = petWithNameAge(sname, iage)
  setType(jpet, "Wolf")
  setColor(jpet, icolor)
  return jpet
endfuction

int functioncolor(int jpet) global
  return getInt(jpet, "color")
endfunction

string function setColor(int jpet, int icolor) global
  setInt(jpet, "color", icolor)
endfunction
```