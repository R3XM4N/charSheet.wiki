# FillTextBoxes<T>(T[] data, TextBox[] textBoxes)
Takes the array of data and puts it into a same length array of textboxes into their .Text property as a string.

# FillTextBoxesReadableProf(int[] data, TextBox[] textBoxes,List<int> bonus,int proefficency)
Used only for putting data with proefficencies into the tables this one only takes int data, just don't reuse FillTextBoxes<T> is better

# T[] FillFromBoxes<T>(TextBox[] textBoxes)
Reads .Text property of all textboxes and for each one tries to turn it into the requested type of data requested, used for getting data to save from boxes

# string SerializeToJson<T>(T toserialize)
Takes the Type/Object to be serialized and serializes it into a string using the .json formatting onto multiple lines, this uses the serializer from Newtonsoft.json.

# T Deserialize<T>(string json)
Uses the newtonsoft.json deserializer to deserelize an json formated string into the called Type.

# void ToJsonFile<T>(T toserialize,string fileLocation)
Saves the chosen Type/object as a .json file in the filelocation.

#T FromJsonFile<T>(string filePath)
Reads the selected file in the filePath and deserializes it using an deserializer and returns the requested type/Object.