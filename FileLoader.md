# FileLoader
## Usage
This class is automatically called by `Display`. Below is an example program that demonstrates how to load data.

	#include <iostream>
	#include "file_loader.h"
	
	int main( void )
	{
		FileLoader file("test.txt");
		if(file.Load() == 0)
			std::cout << file << std::endl;		//shows loaded content
		std::cout << file.data[0].objFilePath << std::endl;	// access to objFilePath variable of the object 0
		return 0;
	
	}


***
## Class data members

* private:
	+ _std::string_ DefaultPath
		- default path of the file to load. Used by Load()

* public:
	+ _std::vector<RawObjData> data_
		- stores [data](https://github.com/huntekah/Interior_decorator-OpenGL_Project/wiki/RawObjectData) about object.

## Class member functions
* int Load(const std::string path = DefaultPath)
	+ Loads Data from the file `path` into the `data vector`
* int Save(const std::string path = DefaultPath)
	+ Saves the Data about objects to file.
* void SetPath(const std::string path)
	+ Changes DefaultPath
* RawObjData& get(unsigned id);
	+ Returns reference to Data[id] Object