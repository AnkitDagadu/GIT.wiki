# GIT
This repo is for GIT command and GITHUB

Ankit@LAPTOP-R7S58MDF MINGW64 ~/Desktop/GIT
$ git config --global user.name "Ankit"

Ankit@LAPTOP-R7S58MDF MINGW64 ~/Desktop/GIT
$ git config --global user.email "ankitdagadu1@gmail.com"


GIT MODULE - is a workspace (C:\Users\Ankit\Desktop\GIT)
my app - is a project (C:\Users\Ankit\Desktop\GIT\GIT MODULE)

$  git init
Initialized empty Git repository - it will create local repository in the folder from where we have run the command

$ git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        f1.txt

nothing added to commit but untracked files present (use "git add" to track)

git status - will show which file is in non staging area

$ git add f1.txt
git add command is used to bring the file from non-staging to staging

$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   f1.txt

$ git commit
It is commit to git, that way git will able to track and version control for file

$ git log
commit 21026144ee14ae4b002419dcf6a40866b6fd24fa (HEAD -> master)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Wed Mar 4 09:25:50 2026 +0530

    This is my first command
git log will show the commit details

$ git commit -m "This is my second commit"

$ git log
commit a6191f59a97b5ce092bbec1ab75c98d14d75bd7e (HEAD -> master)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Wed Mar 4 11:54:48 2026 +0530

    This is my second commit

commit 21026144ee14ae4b002419dcf6a40866b6fd24fa
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Wed Mar 4 09:25:50 2026 +0530

    This is my first command
=====

$ rm -rf .git/
This command will delete the local repository

====

$ git init --initial-branch=main

This command is used to create a default branch for repository as main

===

$ git status -v

On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        testproject/

nothing added to commit but untracked files present (use "git add" to track)

If you want detail information
===

$ git status -s
?? testproject/

If you want short information
===

If we add only one file to staging area

$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html
        testproject/

nothing added to commit but untracked files present (use "git add" to track)


$ git add index.html


$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        testproject/



$ git status -s

A  index.html
?? testproject/

====

If you want to add all the file to staging aread then we have to use command: git add .



$ touch f1.txt f2.txt f3.txt



$ git status -s
A  index.html
?? f1.txt
?? f2.txt
?? f3.txt
?? testproject/



$ git add .



$ git status -s
A  f1.txt
A  f2.txt
A  f3.txt
A  index.html
A  testproject/abc.txt.txt

====

If we want to bring back few files from staging area to non-staging area



$ git status -s

A  f1.txt
A  f2.txt
A  f3.txt
A  index.html
A  testproject/abc.txt.txt



$ git rm --cached f1.txt  f2.txt  f3.txt

rm 'f1.txt'
rm 'f2.txt'
rm 'f3.txt'



$ git status -s

A  index.html
A  testproject/abc.txt.txt
?? f1.txt
?? f2.txt
?? f3.txt

====
Git HEAD Explained
In Git, HEAD is a symbolic reference that points to your current position in the repository’s commit history. Think of it as a marker that tells Git “this is where you are right now.”
Key Concepts
- HEAD points to the latest commit on the branch you’ve checked out.
- When you switch branches with git checkout, HEAD moves to the tip of that branch.
- HEAD can also point directly to a specific commit if you’re in a detached HEAD state (e.g., after checking out a commit by hash instead of a branch).
Common Uses of HEAD
- View the latest commit:
git show HEAD
- Reset staged changes:
git reset HEAD
- Restore a file to its last committed state:
git checkout HEAD -- filename
- Amend the latest commit:

git commit --amend


Variations of HEAD
- HEAD^ → the parent of the current commit.
- HEAD~1 → also the parent of the current commit (same as HEAD^).
- HEAD~2 → the grandparent (two commits back).
- HEAD@{n} → the nth prior position of HEAD in the reflog (useful for undoing mistakes).

👉 In short: HEAD is your "you are here" marker in Git. It moves as you switch branches or commits, and you can use it to reference the latest commit or navigate backward in history.

==

$ git commit -a -m "modified f2.txt"

====
Question: If you have already committed a file and you have do modification in that commit file?

$ git commit --amend

$ git commit --amend --no-edit

=====
Once task is completed, you can give sign off using below command. Sign off can be given by lead who will review the code


$ git commit -s -m "task done"

[main 636d924] task done
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 taskdone.txt


$ git log

commit 636d92409c56b1ba81035e1b6e792de799b47d98 (HEAD -> main)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:12:19 2026 +0530

    task done

    Signed-off-by: Ankit <ankitdagadu1@gmail.com>
============

Can we have empty commit in git?

$ git commit --allow-empty -m "dummy"

[main 6a530c6] dummy

$ git log

commit 6a530c66250aef004031cee02ff228ca2ec33d0f (HEAD -> main)
commit 6a530c66250aef004031cee02ff228ca2ec33d0f (HEAD -> main)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:16:07 2026 +0530

    dummy
================
To check git log for last 3 commit

$ git log -n 3

====
we can control git log by below commands

$ git log --pretty=short
commit 6a530c66250aef004031cee02ff228ca2ec33d0f (HEAD -> main)
Author: Ankit <ankitdagadu1@gmail.com>

    dummy

commit 636d92409c56b1ba81035e1b6e792de799b47d98
Author: Ankit <ankitdagadu1@gmail.com>

    task done

commit b9870b375476c5a85250798a3ba1865508223596
Author: Ankit <ankitdagadu1@gmail.com>

    modified f2.txt and added temp.txt


$ git log --pretty=full
$ git log --pretty=fuller

=============
We want to know what all activity happened in commit

$ git log -p

==========
$ git log --pretty=format"%h"
format6a530c6
format636d924
formatb9870b3
format9362ef6
format0f47b8a
formateaa4d56
format1065033


$ git log --pretty=format"%h %s"
format6a530c6 dummy
format636d924 task done
formatb9870b3 modified f2.txt and added temp.txt
format9362ef6 modified f1.txt
format0f47b8a created demo123.txt
formateaa4d56 created f1 f2 f3
format1065033 created two files index.html and abc.txt


$ git log --pretty=format"%h %s %an"
format6a530c6 dummy Ankit
format636d924 task done Ankit
formatb9870b3 modified f2.txt and added temp.txt Ankit
format9362ef6 modified f1.txt Ankit
format0f47b8a created demo123.txt Ankit
formateaa4d56 created f1 f2 f3 Ankit
format1065033 created two files index.html and abc.txt Ankit


$ git log --pretty=format"%h %s %ae"
format6a530c6 dummy ankitdagadu1@gmail.com
format636d924 task done ankitdagadu1@gmail.com
formatb9870b3 modified f2.txt and added temp.txt ankitdagadu1@gmail.com
format9362ef6 modified f1.txt ankitdagadu1@gmail.com
format0f47b8a created demo123.txt ankitdagadu1@gmail.com
formateaa4d56 created f1 f2 f3 ankitdagadu1@gmail.com
format1065033 created two files index.html and abc.txt ankitdagadu1@gmail.com

======
If we want to see commit for last 1 week


$ git log --since="1 week ago"

commit 6a530c66250aef004031cee02ff228ca2ec33d0f (HEAD -> main)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:16:07 2026 +0530

    dummy

commit 636d92409c56b1ba81035e1b6e792de799b47d98
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:12:19 2026 +0530

    task done

    Signed-off-by: Ankit <ankitdagadu1@gmail.com>

==
If we want to see commit for yesterday

$ git log --since="yesterday"
commit 6a530c66250aef004031cee02ff228ca2ec33d0f (HEAD -> main)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:16:07 2026 +0530

    dummy

commit 636d92409c56b1ba81035e1b6e792de799b47d98
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:12:19 2026 +0530

    task done

====
If we want to see commit for one month ago
$ git log --since="1 month ago"

======

If we want to see the commit from some date range

$ git log --since="2026-03-01" --until="2026-03-05"
commit 6a530c66250aef004031cee02ff228ca2ec33d0f (HEAD -> main)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:16:07 2026 +0530

    dummy

commit 636d92409c56b1ba81035e1b6e792de799b47d98
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:12:19 2026 +0530

    task done

====

If we want to see the commit from any user

$ git log --author="Ankit"
commit 6a530c66250aef004031cee02ff228ca2ec33d0f (HEAD -> main)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 09:16:07 2026 +0530

    dummy

====
Search commit with specifi word

$ git log --grep="modified"
commit b9870b375476c5a85250798a3ba1865508223596
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Wed Mar 4 19:53:15 2026 +0530

    modified f2.txt and added temp.txt

commit 9362ef6ea2deebfab2f90a771ca5399879fed113
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Wed Mar 4 19:49:40 2026 +0530

    modified f1.txt
==================

GIT RESET

$ git reset --soft c79d61fc13a84a317f4883bcfe34c3c0b23e5117

$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   f1.txt

$ git diff --staged
diff --git a/f1.txt b/f1.txt
index 678d3bc..c43f96a 100644
--- a/f1.txt
+++ b/f1.txt
@@ -1,3 +1,5 @@
 This is line one..!!

-This is line two..!!
\ No newline at end of file
+This is line two..!!
+
+This is line three..!!
\ No newline at end of file


$ git log
commit c79d61fc13a84a317f4883bcfe34c3c0b23e5117 (HEAD -> master)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 15:33:10 2026 +0530

    commit 2

commit 67d44b1038eb1853f2219d710bde0e2ab09b878a
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Thu Mar 5 15:32:11 2026 +0530

    commit 1


$ git reset --mixed c79d61fc13a84a317f4883bcfe34c3c0b23e5117
Unstaged changes after reset:
M       f1.txt


$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   f1.txt

no changes added to commit (use "git add" and/or "git commit -a")

$ git reset --hard c79d61fc13a84a317f4883bcfe34c3c0b23e5117

=====

GIT REVERT

$ git log --oneline
3a9c6bc (HEAD -> master) Droppy
f48dcd1 Jerry
791fed9 tom

$ git revert 3a9c6bc

$ git log --oneline
ba192c9 (HEAD -> master) Revert "Droppy"
3a9c6bc Droppy
f48dcd1 Jerry
791fed9 tom

$ git checkout 3a9c6bc

===================
Branching

$ git branch
* master

$ git branch ankit

$ git branch
  ankit
* master

$ git log
commit a6191f59a97b5ce092bbec1ab75c98d14d75bd7e (**HEAD -> master, ankit**)
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Wed Mar 4 11:54:48 2026 +0530

    This is my second commit

commit 21026144ee14ae4b002419dcf6a40866b6fd24fa
Author: Ankit <ankitdagadu1@gmail.com>
Date:   Wed Mar 4 09:25:50 2026 +0530

    This is my first command


$ git checkout ankit
Switched to branch 'ankit'

Ankit@LAPTOP-R7S58MDF MINGW64 ~/Desktop/GIT/GIT MODULE/my app (ankit)

=====
To delete branch

$ git branch -d ankit-1

$ git branch -D ankit-1
Deleted branch ankit-1 (was 7775d84).

===

to switch between the branched

$ git switch feature1
Switched to branch 'feature1'

$ git checkout master
Switched to branch 'master'

============

to merge content from feature branch to master branch; we need to be in master branch then run below commands.

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/my website (master)
$ git merge feature1

=====

Cherry-pick  ----> instead of merge command, we can use cherry-pick to merge the commit to different branch, we can merge selected commit using cherry pick

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/sample new (feature1)
$ git log --oneline
d4a274d (HEAD -> feature1) created demo123.txt
191eae8 (master) wrote content in f1.txt
0b6a32b created a f1.txt

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/sample new (feature1)
$ git switch master
Switched to branch 'master'

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/sample new (master)
$ git log --oneline
191eae8 (HEAD -> master) wrote content in f1.txt
0b6a32b created a f1.txt

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/sample new (master)
$ git cherry-pick d4a274d
[master d5521b4] created demo123.txt
 Date: Sun Mar 22 07:02:53 2026 +0530
 1 file changed, 1 insertion(+)
 create mode 100644 demo123.txt

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/sample new (master)
$ git log --oneline
d5521b4 (HEAD -> master) created demo123.txt
191eae8 wrote content in f1.txt
0b6a32b created a f1.txt

===============

GIT HUB remote repository

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/Automation (master)
$ git remote

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/Automation (master)
$ git remote add origin https://github.com/AnkitDagadu/Automation.git

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/Automation (master)
$ git remote
origin

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/Automation (master)
$ git remote -v
origin  https://github.com/AnkitDagadu/Automation.git (fetch)
origin  https://github.com/AnkitDagadu/Automation.git (push)

====

$ git push -u origin master

Ankit@LAPTOP-R7S58MDF MINGW64 /d/practice/GIT/GIT MODULE/Automation (feature1)
$ git push -u origin feature1

=========

Once you setup upstrem using push -u , you do not need to do it everytime

to push the file/code you need to use below command

$ git push

===

command to check local and remote branch

$ git branch
  feature1
  feature2
* master


$ git branch -r
  origin/feature1
  origin/feature2
  origin/master

==============

clone remote repository to local

$ git clone https://github.com/AnkitDagadu/terraform-practice.git

====
Command to download the remote changes and fetch the remote tracking branches
  
git fetch


git merge origin/master

git pull command will help you fetch and merge at same time

=====

if some branches are deleted in remote and we want same to be reflected in local then we need to use fetch prune

git fetch --prune

====

git fetch origin master

git fetch --all

===
