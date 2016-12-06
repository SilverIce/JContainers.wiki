Set of issues caused by Skyrim architecture you had to deal with, know about..

#### Skyrim stings

Papyrus VM string comparison is case-insensitive. The VM stores and interns equal strings. Thus a string "Agility" stored in JContainers (for ex. imported from a JSON file) and retrieved from JC (via `getStr` for ex.) may turn into "agility" or even "agIlitY" skyrim-string if the VM already has "agility" or "agIlitY" string in it. That's why all string comparison in JContainers also forced to be case insensitive.

#### String encoding

The only encoding supported by JContainers is UTF-8 and ofc. ASCII as it's a subset of UTF-8. The only encoding supported by Papyrus is ASCII. Be careful when processing a string containing any special western, Asian characters, as `StringUtil` assumes it works with ASCII strings, where single byte represents single character, which is ONLY the case for ASCII encoded string.

