# **RawObjectData**
This class provides a structure for a raw data of an object.
## class data members:
* _int_ id
* _glm::mat4_ modelMatrix
        + keeps the info about the model location, rotation and scale.
* File Paths:
	+ _const std::string_ ObjFilePath;
	+ _const std::string_ ObjUVMapPath;
	+ _const std::string_ FragmentShaderPath;
	+ _const std::string_ VertexShaderPath;

## class member functions
Class has a **Copy constructor** , **normal constructor** where the numeric Data can be omitted,
And also provides an overload for the  `std::ostream & operator<<()`  that allows you to display data on the terminal.
