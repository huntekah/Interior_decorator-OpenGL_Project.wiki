# **RawObjectData**
This class provides a structure for a raw data of an object.
## class data members:
* _int_ id
* position
	+ _double_ x, y, z
* Rotation
	+ _double_ RotationX, RotationY, RotationZ
* Scale
	+ _double_ ScaleX, ScaleY, ScaleZ
* File Paths:
	+ _const std::string_ ObjFilePath;
	+ _const std::string_ ObjUVMapPath;
	+ _const std::string_ FragmentShaderPath;
	+ _const std::string_ VertexShaderPath;

## class member functions
Class has a **Copy constructor** , **normal constructor** where the numeric Data can be omitted,
And also provides an overload for the  `std::ostream & operator<<()`  that allows you to display data on the terminal.
