#### Backup skills

Note that this is not complete _Begining->Got-working-mod_ tutorial.

It's known that _racemenu_ command, command that changes PC's race, resets player's skills, thus before changing the race, we'll backup the skills by writing them into a file and will read them back and restore.

That's how high-level part of the code looks like:
```lua
function changeRace(objectreference plr, Race rc)
  backupSkills(plr)
  plr.SetRace(rc)
  restoreSkills(plr)
endfunction
```

Let's assume we have a file _SkyrimDir/Data/SkillList.json_ containing following lines (not going to list all the skills in Skyrim, but note that "illusion", the last element, has no COMA"):
```json
  [
	  "archery",
	  "sneak",
	  "illusion"
  ]
```

Function `backupSkills` backups, writes PC's skills into a _My Games/Skyrim/JCUser/Utilities/skillbackup.json_ file:

```lua
function backupSkills(objectreference plr)
	-- read SkillList.json file containing Skyrim skills
	-- jSkillList is ["archery","sneak", "illusion"]
	-- JValue.readFromFile parses the file contents and (since the file is an array of strings) returns an array (instance of JArray) containing strings
	int jSkillList = JValue.readFromFile("Data/SkillList.json")

	-- instantiate (create) JMap container object to fill it with {skill: number} pairs later
	int jBackup = JMap.object()

	-- cycle through jSkillList's elements (e.g. skills, strings)
	-- JValue.count returns 3
	int i = JValue.count(jSkillList)
	while i > 0
		i -= 1
		-- retrieves skill-string at index 2, 1 and 0
		string skill = JArray.getStr(jSkillList, i)
		int value = plr.getAV(skill)
		-- fill backup with {skill: value} associations
		JMap.setInt(jBackup, skill, value)
	endwhile

	-- create the backup file in _My Games/Skyrim/JCUser/Utilities/skillbackup.json_
	JValue.writeToFile(jBackup, JContainers.userDirectory() + "Utilities/skillbackup.json")
endfunction
```

So, in a result of execution of `backupSkills` we'll got a file at _My Games/Skyrim/JCUser/Utilities/skillbackup.json_ containing:
```json
  {
	  "archery": 30,
	  "sneak": 25,
	  "illusion": 30
  }
```

Restore skills:

```lua
function restoreSkills(objectreference plr)
	-- read the backup file in _My Games/SKyrim/JCUser/Utilities/skillbackup.json_
	int jBackup = JValue.readFromFile(JContainers.userDirectory() + "Utilities/skillbackup.json")

	-- retrieve first JMap's key, skill
	string skill = JMap.nextKey(jBackup)
	while skill
		-- retrieve skill value
		int value = JMap.getInt(jBackup, skill)
		plt.setAV(skill, value)
		-- retrieve next JMap's key
		skill = JMap.nextKey(jBackup, skill)
	endwhile
endfunction
```

#### A bit of variation

Example above is redundant a bit. It stores the skills in a file, while we can simply backup the skills into instance of JMap, change race and restore the skills using that JMap:

```lua
function changeRace(objectreference plr, Race rc)
  int jskills = getSkills(plr)
  plr.SetRace(rc)
  restoreSkills(plr, jskills)
endfunction

int function getSkills(objectreference plr)
	int jSkillList = JValue.readFromFile("Data/SkillList.json")
	int jBackup = JMap.object()

	int i = JValue.count(jSkillList)
	while i > 0
		i -= 1
		string skill = JArray.getStr(jSkillList, i)
		int value = plr.getAV(skill)
		-- fill backup with {skill: value} associations
		JMap.setInt(jBackup, skill, value)
	endwhile

	return jBackup
endfunction

function restoreSkills(objectreference plr, int jBackup)
	-- retrieve first JMap's key, skill
	string skill = JMap.nextKey(jBackup)
	while skill
		-- retrieve skill value
		int value = JMap.getInt(jBackup, skill)
		plt.setAV(skill, value)
		-- retrieve next JMap's key
		skill = JMap.nextKey(jBackup, skill)
	endwhile
endfunction
```