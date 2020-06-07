**Welcome to the LK8000 developers team!!! :-)**

Below are guidelines for using your Git fork in a way that will help the main developers team (Paolo) review and merge your changes.

**Terminology:**

 * **master** - main branch of your local Git repository
 * **origin/master** - main branch of your public LK8000 fork
 * **upstream/master** - main branch of the LK8000 official (blessed) repository
  
**Instructions:**  

1. Your master and origin/master always follow upstream/master. Please DON'T add anything to any "master" branch. If you do, the [[Network|https://github.com/LK8000/LK8000/network]] graph will become very cluttered.
2. If you want to add code, please create a new branch from master and do one or more commits in the new branch. After you're done and have tested your changes, please push that branch to the origin and create a new Pull Request. When Pull Request was merged, please delete your branch.
3. If you want to test changes made by other developers, please create a new branch and merge everything you want there. But please DON'T push that branch to the origin.