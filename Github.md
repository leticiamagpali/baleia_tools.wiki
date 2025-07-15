## **🍄 Pushing changes from local to GitHub**

**1. Check the Current Status of the Repository** <br>
Run the following command to see if there are any uncommitted changes:

```bash
git status
```

* If it shows changes in red under "Changes not staged for commit," it means you need to stage them with git add.
* If there are no changes listed, double-check that you made the edits in the correct folder and repository.

**2. Stage the Changes** <br>
If there are changes, stage them using:

```bash
git add .

# . allows to add all changes at once
```

**3. Commit the Changes** <br> 
After staging, commit the changes with a meaningful message:

```bash
git commit -m "Describe the changes made"
```

**4. Push the Changes** <br>
Once committed, push the changes to the remote repository:

```bash
git push origin main
```

