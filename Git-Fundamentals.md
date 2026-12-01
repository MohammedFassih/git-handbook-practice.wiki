<html>
<body>
<!--StartFragment--><h1><span>Git Fundamentals</span></h1><h2><span>1. Introduction</span></h2><p><span>Git is a distributed version control system used to track changes in files and coordinate development between different contributors.</span></p><p><span>Each Git repository contains its project files and associated history, allowing developers to work independently and synchronize their changes.</span></p><h2><span>2. Repository Structure</span></h2><p><span>A Git repository contains:</span></p><ul><li><p><span>A working directory where files are modified.</span></p></li><li><p><span>A staging area where changes are prepared for committing.</span></p></li><li><p><span>A Git directory containing repository metadata and history.</span></p></li></ul><h2><span>3. Fundamental Commands</span></h2>
Command | Purpose
-- | --
git init | Initialize a repository
git clone | Copy an existing repository
git status | Inspect the working tree
git add | Stage modifications
git commit | Record changes
git diff | Compare modifications
git log | Inspect commit history
git branch | Manage branches
git switch | Switch branches
git merge | Integrate branch changes
git pull | Fetch and integrate remote changes
git push | Publish local commits

<h2><span>4. Local and Remote Repositories</span></h2><p><span>A local repository is maintained on the developer's computer, whereas a remote repository provides a shared location for storing and exchanging project history.</span></p><p><span>A typical workflow involves:</span></p><ol start="1"><li><p><span>Initializing or cloning a repository.</span></p></li><li><p><span>Modifying project files.</span></p></li><li><p><span>Staging and committing modifications.</span></p></li><li><p><span>Connecting to a remote repository.</span></p></li><li><p><span>Pushing commits to GitHub.</span></p></li></ol><h2><span>5. Branching</span></h2><p><span>Branches allow developers to work on separate features or improvements without directly modifying the main development branch.</span></p><p><span>A feature branch can be created with:</span></p><pre><code><span>git switch -c feature-example</span></code></pre><p><span>Once the work is complete, its changes can be reviewed and merged into the main branch.</span></p><h2><span>6. Conclusion</span></h2><p><span>Understanding Git repositories, commits, branches and remote synchronization provides the foundation for reliable software development and collaboration.</span></p><!--EndFragment-->
</body>
</html>