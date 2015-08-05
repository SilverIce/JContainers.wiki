Set of issues caused by Skyrim architecture you had to deal with, know about..

#### Skyrim stings

Skyrim strings are case-insensitive. Skyrim VM reuses (interns) equal strings. Thus a string "Agility" imported from JContainers may turn into "agility" or even "agIlitY" if VM already contains "agility" or "agIlitY" string. Thant's why all string comparison in JContainers is case insensitive.

#### String encoding

The only encoding supported by JContainers is UTF-8 and ofc. ASCII as it's subset of UTF-8. Be careful when processing any western, asian strings, as default `String` processing script assumes it works with ACII strings, where single byte represents single character, which is not always the case for UTF-8 encoded string. You'd better use some UTF-8 string processing library.

#### Dynamic forms

There are static and dynamic forms in Skyrim. The first ones are persistent (any Creation Kit entry, like Quest, unique NPC and etc. is static, persistent form) and the last ones can be deleted any time. Skyrim reuses dynamic form identifiers. So, one day 0xffabcde0 may point to dynamically spawned bear in some cave and later it will point to a guard in the city.

JContainers stores form identifiers, not the forms.
