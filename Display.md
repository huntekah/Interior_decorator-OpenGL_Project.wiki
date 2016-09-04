# Display
***
## About
This class is the main class of the project. It allows to draw objects and move them on the screen. 
***
## Class members
### private:
	
* double lastTime;
	+ This variable is used to measure time between calls of SetDeltaTime();
	/* corelation between porgramID and specific Object;
	(since two or more objects can have the same programID) */
* std::vector<int> ObjToProgramID;
	+ This variable binds model with its ProgramID.  If we'd like to know which programID belongs to  the object data[i], we simply run `programID[ ObjToProgramID[i] ]`.
	+ The idea it that since many Fragment and Vertex shaders are used repeatedly, we might load them just once and then use it multiple times. Same thing applies to all the data members marked with `// 1.. many`	
* GLFWwindow *const&window;
	+ reference to a window in order to use it internally (without calling it from outside), as it is essential for many functions.

* void InitializeVertexArray();
	+ Used in constructor to initialize Vertex Arrays _// for more info look at the_ [tutorial9](http://www.opengl-tutorial.org/) _- several objects_.
* void InitializeShaders();
	+ Used in constructor to initialize Shaders.
*	void GetHandleMVP();
	+ Used in constructor to get handle to MVP.
*	void LoadTextures();
	+ Used in constructor to load textures.
*	void LoadOpenGLObjects();
	+ Used in constructor to...
*	void LoadIntoVBO();
	+ Used in constructor to load objects into VBO.
*	void InitializeTime(); 
	+ inicializes lastTime and DeltaTime Variables.
*	double SetDeltaTime();
	+ updates deltaTime Variable with a time between last call of this function.
*	void InitializeDrawObjects();

*	double deltaTime;
	+ variable that hold's time between two calls of SetDeltaTime().
	
### public:
*	Display(std::string, GLFWwindow*const&);
	+ Constructor That Initializes the relevant stuff.
	+ First parameter is the path to the file with object data. Second is just a window.
*	~Display();
	+ Destroys all relevant structures.
*	bool Draw();
	+ Draws all the objects on the screen
*	void Save();
	+ Allows to save the current position of all the objects.
*	void Translate(int id, double x, double y, double z);
*	void Translate(int id, glm::vec3 translation);
	+ Performs translation on certain object.
*	void Scale(int id, double x, double y, double z);
*	void Scale(int id, glm::vec3 scale);
	+ Scales id'th object. 
*	void Rotate(int id, glm::quat rotation);
*	void Rotate(int id, double yaw, double pitch, double roll);
	+ Rotates id'th object.