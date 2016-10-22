Welcome to the temporal wiki!

The usage of git revert introduce a new commit that reverses the effects of a given commit. For example:

Create a new git directory:

$ git init temporal


$ echo test >> master_file

$ git add master_file

$ git commit -m “First commit”

# [master (root-commit) d579530] First commit

# 1 file changed, 1 insertion(+)

# create mode 100644 master_file


$ echo “more tests” >> master_file

$ git commit -m “Second commit” master_file

# [master 0869242] Second commit

# 1 file changed, 1 insertion(+)


$ echo “more and more tests” >> master_file

$ git commit -m “Third commit” master_file

# [master 68b5d31] Third commit

# 1 file changed, 1 insertion(+)


$ git show-branch --more=5

# [master] Third commit

# [master^] Second commit

# [master~2] First commit


$ git revert master~1

# error: could not revert 0869242... Second commit

#hint: after resolving the conflicts, mark the corrected paths

# hint: with 'git add <paths>' or 'git rm <paths>'

# hint: and commit the result with 'git commit'


To revert we need to commit afterwards

$ git commit -m "Fourth commit (Back to the Second commit)" master_file

# [master 71f55db] Fourth commit (Back to the Second commit)

# 1 file changed, 3 insertions(+)


$ git cat master_file

# test

# <<<<<<< HEAD

# more tests

# more and more tests

# +=======

# +>>>>>>> parent of 0869242... Second commit


$ git show-branch --more=5

# [master] Fourth commit (Back to the Second commit)

# [master^] Third commit

# [master~2] Second commit

# [master~3] First commit


The usage of git reset is to simply redo or eliminate the topmost commit on a branch. For example you think the last commit is wrong and you want to go back, but you **don’t want** to change the contents of your files use:

$ git reset HEAD^

# Unstaged changes after reset:

# M       master_file


$ git diff

# diff --git a/master_file b/master_file

# index 894d286..9664d70 100644

# --- a/master_file

# +++ b/master_file

# @@ -1,3 +1,6 @@

# test

# +<<<<<<< HEAD

# more tests

# more and more tests

# +=======

# +>>>>>>> parent of 0869242... Second commit


$ git show-branch --more=5

# [master] Third commit

# [master^] Second commit

# [master~2] First commit


To discard the changes if you don’t like them use:

$ git checkout -- master_file

$ cat master_file

# test

# more tests

# more and more tests


If you **want **to reset the contents of your files use and **erase (overwrite)** everything you have done, use:

$ git reset --hard HEAD^


$ cat master_file

# test

# more and more tests


$ git show-branch --more=5

# [master] Second commit
# [master^] First commit