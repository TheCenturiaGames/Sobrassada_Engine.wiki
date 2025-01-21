## Casing

- FileNames
- variableNames
- FunctionNames
- ClassNames
- memberNames
- MethodNames
- INITIALS

![Pasted image 20250111152723](https://github.com/user-attachments/assets/e6368f69-9f8c-4f02-92f5-27d00995ca31)

## Brackets and scopes

Brackets must be in a new line.

```cpp
Application::~Application()
{
	for(list<Module*>::iterator it = modules.begin(); it != modules.end(); ++it)
    {
        delete *it;
    }
}
```

Single line if statements go in the same line.

```cpp
if (inputModule == nullptr) return UPDATE_CONTINUE;
```

Example for if/else statements

```cpp
if (CONDITION)
{
	doSomething();
}
else if (CONDITION2)
{
	doSomethingElse();
}
else
{
	doFinalThing();
}
```

## Imports
Order (separate blocks with a blank line):

1. Header file
2. Project (internal) files
3. Library (external) files

## Class Structure

Privacy order:

1. Public
2. Protected
3. Private

Use different public: / private: for variables and functions for easier distinction

```cpp
class Duck
{

public:

	void Init();
	void Update();
	
private:

	void ChangeNest();
	
private:

	Nest* CurrentNest;
}
```

Functions and variables order:

1. Constructors / Destructors
2. Overridden Methods
3. Class methods
4. Getters
5. Setters
6. Variables

## Comments

Comments should only be used if necessary, by using the correct variable names the code should be self explanatory.

In case the code is hard to understand due to optimizations or using some certain algorithm or math, put a comment on top of the function with an explanation or link / reference to it.

## Other
To format your code beofre commiting you can use Crtl + K and after Ctrl + D to autoformat the file.

For managing correctly the Github branches main is protected, for creating the big feature branches: 

- SceneManagement 
- Filesystem
- SpatialPartitioning
- PBR
- LightsNornalMap

Use the following directory structure when creating the branch (PR require 2 reviewers 1 at least Producer / Lead): feautre/*featureBranchName*

And for creating branches with smaller tasks (PR require 1 reviewer):
feautre/*featureBranchName*/*taskName*

And for personal branches:

feautre/*featureBranchName*/*taskName*/*nameAbreviation*-*whatever*