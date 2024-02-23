# void SetBase(string characterName, string characterRace, string characterClass)
Sets the said properties for the Chracter class.

# void AddXP(int ammount)
Adds the XP to the character and then checks if the character meets a specific LVL requirements and sets the appropriate LVL.

# void SetImage(Image image)
Saves the Image as a string for character.

# Image GetImage()
Returns the image formated as a string in the form of a Image Type.

# void stats.Set(int[] stats) 
Sets the stats of a character using the data in an int array.

# int[] stats.Get()
Returns all the stats as a int array.

# int[] stats.GetRollValues()
Returns the roll version of a stat(x/2 - 10)

# void savingThrows.Set(int[] throws) 
Sets the throws of a character using the data in an int array.

# int[] savingThrows.Get()
Returns all the throws as a int array.

# void skills.Set(int[] skills) 
Sets the skills of a character using the data in an int array.

# int[] skillsThrows.Get()
Returns all the skills as a int array.

# void SaveAsFile(string location)
Uses a DataHandler to save the object as a file in the chosen location.