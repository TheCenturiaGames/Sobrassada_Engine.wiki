1. Before starting a task, check if it is dependent on another task. Most dependencies are added to the issue in youtrack, but some might be missing. Update them please!
	
2. For every task, generate a new branch with its task id in the branch name. (Example: branchName_"TaskID") That way, all edits will automatically be mapped to the task in Youtrack.
	The source for a task branch is a userstory branch, or for us a feature branch. We will use the naming convention as before for these (Example: feature/branchName_"UserstoryID"). The source for these feature branches is main.
	For bugs, please generate a branch from main with the name bug/bugName_"BugID".
	Userstories are not shown on our scrum board, but can be accessed by selecting the linked parent issue (Shown under the tab "Subtask of" in the task.
	Featurebranches will be shared by multiple tasks, so before creating one please check if it already exists.
	When commiting, please also add your TaskID somewhere in the commit message. These commits will then be automatically linked as well. 

3. After you finish a task:
	- Document changes inside the issue if applicable (A screenshot of an editor for example) for the testers
	- Create and update the tasks class diagram in miro and add a link to it in the task comment
	- Generate a pull request from the task branch to its associated feature branch
	- Add the spent time estimate to the youtrack task (You can also add the type of work and a description, its up to you if you want to add that.
	- Move the task into the To Test state
		
4. Testing tasks and merging: 
- Assign yourself to the task and add a quick comment so others can see that someone is already testing it
- Test everything thorougly, ask the developer if something is not clear
- Case everythings ok:
	- Approve and merge the pull request
	- Add the tasks class diagram into the main engine diagram
	- Add your spent testing time to the task
	- Move the task into the Done state
- Case problem:
	- Reject the pull request and add a comment whats wrong
	- Add the same comment to the task in youtrack
	- Add your spent testing time to the task
	- Move the task back to the In Progress state and assign the original person to the task again