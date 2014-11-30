**Backup skills**

Let's change player's race via _racemenu_ command, but before doing this, we'll backup our skills by into a file:

```lua
function backupSkills(objectreference plr)
	-- read a file containing Skyrim's skills
	int jSkillList = JValue.readFromFile("Data/jSkillList.json")
	-- create JMap container object
	int jBackup = JMap.object()
	-- cycle through jSkillList's elements (strings)
	int i = JValue.count(jSkillList)
	while i > 0
		i -= 1
		string skill = JArray.getStr(jSkillList, i)
		int value = plr.getAV(skill)
		-- fill backup with {skill: value} associations
		JMap.setInt(jBackup, skill, value)
	endwhile

	-- create the backup file in _My Games/SKyrim/JCUser/Utilities/skillbackup.json_
	JValue.writeToFile(jBackup, JContainers.userDirectory() + "Utilities/skillbackup.json")
endfunction
```

_Data/SkillList.json_ file content:
```json
  [
	  "archery",
	  "sneak",
	  "illusion",
	  "not going to list all the skills in Skyrim, note that last array element has no COMA"
  ]
```

resulting _My Games/SKyrim/JCUser/Utilities/skillbackup.json_ content:
```json
  {
	  "archery" : 30,
	  "sneak": 25,
	  "illusion": 30
  }
```

Now we can restore our skills during the current gaming session, or from any save:
```lua
function restoreSkills(objectreference plr)
	-- read the backup file in _My Games/SKyrim/JCUser/Utilities/skillbackup.json_
	int jBackup = JValue.readFromFile(JContainers.userDirectory() + "Utilities/skillbackup.json")

	-- retrieve first JMap's key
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