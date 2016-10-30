# Explanation
This is a github workflow standard I have used with other github projects and I believe would be beneficial for our group to attempt to follow some kind of standard workflow so we don't trip over our own feet.  Once again, this is a suggestion, but I believe it would be a good idea.

We are also going to be using the Projects section of Github to monitor the flow of our project.  There are 5 columns setup, Triage, Backlog, In Progress, Review, and Verified.

Triage: Task has been created and is awaiting prioritization.
Backlog: Task has been prioritized and placed in the correct location within the backlog, these are tasks that waiting to be assigned or started.
In Progress: Task has been assigned to a collaborator and they have begun work on that task.
Review: The collaborator has submitted a Pull Request for the task and is awaiting approval.
Verified: The task has been completed and passed code review.

# Workflow Standards
There are many standard practices involving git and github when collaborating on a group project.

## Git Standards
### Issues
The way that projects are often organized is the high level requirements of the project are broken down into individual tasks called **issues**.  These issues are then assigned to individual collaborators or a collaborator can pick up an issue. Please make sure that if you create a task that you add it to the Triage section of the Project in the Projects tab.

### Branches
The collaborator will then create a branch from the master branch, this allows the collaborator to work on the task and make changes to the project without affecting the **master** branch.  If the issue you are working on is dependent on a branch that has not yet been merged into master, you will create a branch from master, merge the branch your issue is dependent on into the newly created branch, then implement your issue. 

Please make sure that when you have begun work on a task that you move the task from backlog to in progress in the project under the Projects Tab.

The **name of the branch must follow the format**, issueN where N is equal to the issue number on github. Example, issue15.  This allows people working on the project to be able to associate your branch with the issue its attempting to implement.

**Collaborators are never permitted to work directly with master ever.**


### Pull Request
Once a collaborator has completed their task they will push their branch to github and create a **pull request** from their branch to master.  Once the pull request has been created, it will require one of the team leaders to review and approve of the pull request.

Please make sure to move the task from in progress to review in the project under the Projects tab.

At this point the reviewer can also leave comments in the pull request, stating changes that may need to be made or inquiring for the reason why the collaborator chose to do something.

If there are comments, address all comments on the same branch. After addressing the comments, update the comment stating that you have addressed the comment. Remember to push the modified code to the remote branch. This should update the original pull-request with the newly modified code.

Once the pull request has been approved by a team leader it is the collaborators responsibility to merge the pull request.  

After you have merged the branch, please close the task, delete the branch, and go to the project under the Projects task and move the task to verified.
