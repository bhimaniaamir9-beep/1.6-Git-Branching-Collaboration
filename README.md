# 1.6-Git-Branching-Collaboration
## 1. Create a new Git repository for a 'FoodieReview' app, make an initial commit on the main branch with a README.md describing the project, and push it to your GitHub account.

### Steps
1. Create a new folder named `FoodieReview`.
2. Open this folder in VS Code.
3. Open Terminal and run the following commands.

mkdir FoodieReview
cd FoodieReview
git init
git branch -M main
Create a file named `README.md` and add this project description:

```markdown
# FoodieReview

FoodieReview is a simple food review application.
Users can share their food ratings and reviews.
The project is created to practice Git and GitHub.
```

Save the file, then run:

git add README.md
git commit -m "Initial commit: add FoodieReview README"
git remote add origin https://github.com/YOUR_USERNAME/FoodieReview.git
git push -u origin main
### Explanation
- `git init` creates a new local Git repository.
- `git branch -M main` names the current branch `main`.
- `git add` stages the README file.
- `git commit` saves the changes in Git history.
- `git remote add origin` connects the local repository to GitHub.
- `git push -u origin main` uploads the main branch to GitHub.

**Expected result:** A public or private repository named `FoodieReview` appears in your GitHub account with a `README.md` file.

**Screenshot placeholder:** Insert screenshots of the README file, successful commit, and GitHub repository page.
## 2. Create a new branch called 'feature/add-rating' from main, add a file rating.js with a function addRating() that logs a sample rating, commit and push this branch to GitHub.

### Steps
First, make sure you are on the main branch and it is up to date.

git switch main
git pull origin main
git switch -c feature/add-rating
Create a file named `rating.js` and write this JavaScript code:

function addRating() {
    console.log("Sample rating: 5 stars");
}

addRating();
Save the file and run these Git commands:

git add rating.js
git commit -m "Add rating function"
git push -u origin feature/add-rating
### Explanation
- `git switch -c` creates a new branch and switches to it.
- `rating.js` contains the `addRating()` function.
- `console.log()` displays a sample rating in the console.
- The commit records the new file on the feature branch.
- The push command uploads the branch to GitHub.

**Expected output when the JavaScript file is run with Node.js:**
```text
Sample rating: 5 stars
```

**Screenshot placeholder:** Insert screenshots showing the code, commit, and `feature/add-rating` branch on GitHub.
## 3. Simulate a merge conflict: On the main branch, edit rating.js to add a comment '// main branch update' and commit. Then, on 'feature/add-rating', add a different comment '// feature branch update' to the same line and commit. Attempt to merge 'feature/add-rating' into main and resolve the conflict locally.

### Steps

**A. Make a change on main**

Switch to main:

git switch main
Open `rating.js`. Add the following comment immediately above the function:

// main branch update
function addRating() {
    console.log("Sample rating: 5 stars");
}

addRating();
Save and commit the change:

git add rating.js
git commit -m "Update rating file on main branch
**B. Make a different change on feature/add-rating**

Switch to the feature branch:

git switch feature/add-rating
Open `rating.js` and add a different comment at the same location:

// feature branch update
function addRating() {
    console.log("Sample rating: 5 stars");
}

addRating();
Save and commit:

git add rating.js
git commit -m "Update rating file on feature branch
**C. Attempt the merge**

Switch back to main and merge the feature branch:

git switch main
git merge feature/add-rating
Git may show a message similar to:
```text
CONFLICT (content): Merge conflict in rating.js
Automatic merge failed; fix conflicts and then commit the result.
```

This happens because both branches changed the same line in `rating.js`.

**D. Resolve the conflict locally**

Open `rating.js`. Git will show conflict markers similar to:

<<<<<<< HEAD
// main branch update
=======
 // feature branch update
>>>>>>> feature/add-rating
function addRating() {
    console.log("Sample rating: 5 stars");
}

addRating();
Choose the final content you want to keep. For this assignment, keep both comments and remove all conflict markers:

// main branch update
// feature branch update
function addRating() {
    console.log("Sample rating: 5 stars");
}

addRating();
Save the file, mark the conflict as resolved, and complete the merge commit:

git add rating.js
git commit -m "Resolve merge conflict in rating.js"
git status
### Explanation
- A merge conflict occurs when Git cannot automatically combine changes made to the same part of a file.
- `<<<<<<<`, `=======`, and `>>>>>>>` are conflict markers added by Git.
- We resolved the conflict by keeping both comments and deleting the markers.
- `git add` marks the file as resolved, and `git commit` completes the merge.

**Expected result:** `git status` should report that the working tree is clean.

**Screenshot placeholder:** Insert screenshots of the merge-conflict message, resolved `rating.js`, and successful merge commit.
## 4. After resolving the conflict, push your changes and open a Pull Request (PR) on GitHub from 'feature/add-rating' to main. In the PR description, explain how you resolved the merge conflict.

### Steps

After the merge conflict is resolved and committed on `main`, push the updated main branch:

git push origin main
The feature branch was already pushed in Question 2. If you made any additional changes directly on that branch, push them too:

git switch feature/add-rating
git push origin feature/add-rating
**Important:** The merge in Question 3 was performed locally from `feature/add-rating` into `main`. Therefore, the feature branch may already be included in `main`. GitHub may show that there are no changes to compare, so a new PR from `feature/add-rating` to `main` may not be possible after that merge.

To complete the requested PR workflow, create the PR before merging the feature branch, or use a fresh feature branch containing a new commit. Do not create a misleading PR just to show a PR screenshot.

### Open a Pull Request on GitHub
1. Open your `FoodieReview` repository on GitHub.
2. Select **Pull requests**.
3. Click **New pull request**.
4. Set the base branch to `main` and the compare branch to `feature/add-rating`.
5. Click **Create pull request**.
6. Add a title and description.

**Sample PR title:**
```text
Add rating function to FoodieReview
```

**Sample PR description:**
```text
This pull request adds the addRating() function in rating.js.

Merge conflict resolution:
A conflict occurred because the main and feature branches changed the same line.
I resolved it locally by keeping both branch comments and removing Git's conflict markers.
I then staged the resolved file and committed the merge.
```

**Screenshot placeholder:** Insert a screenshot of the PR page showing its title, base branch, compare branch, and description.
## 5. Fork a public repository of any open-source project you like on GitHub (for example, a simple calculator app), clone it to your local machine, create a new branch called 'feature/indian-currency', and add a comment in any file describing how you would adapt the app for Indian users. Push your branch and create a Pull Request to the original repository.

### Steps

**A. Fork a public repository**
1. Sign in to GitHub.
2. Find a public open-source project, such as a simple calculator app.
3. Open its repository page and click **Fork**.
4. Select your GitHub account as the owner and create the fork.

**B. Clone your fork**

Copy the URL of your fork and run:

git clone https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git
cd REPOSITORY_NAME
**C. Create the required branch**

git switch -c feature/indian-currency
**D. Add an Indian-user adaptation comment**

Open any suitable source file in the project. Add a comment appropriate to that file. For example, in a JavaScript file:

// For Indian users, support INR (₹), use the Indian number format,
// and display currency values in rupees where applicable.
Save the file and commit your change:

git add .
git commit -m "Add Indian currency adaptation note"
git push -u origin feature/indian-currency
**E. Create a Pull Request to the original repository**
1. Open your fork on GitHub.
2. Click **Contribute** or **Compare & pull request** (if shown).
3. Set the base repository to the original project.
4. Set the base branch to `main` (or the original project's default branch).
5. Set the head repository to your fork and the compare branch to `feature/indian-currency`.
6. Click **Create pull request**.

**Sample PR title:**
```text
Suggest Indian currency support
```

**Sample PR description:**
```text
This pull request adds a comment describing possible adaptations
for Indian users, including INR (₹) support and Indian number formatting.
```

**Screenshot placeholder:** Insert screenshots of the original repository, your fork, the new branch, and the Pull Request page.
