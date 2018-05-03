= Receiving updates

== To be done only once
By default, your local repository is linked to only one remote repository, i.e. the fork you created.
It is possible to link more than one remote repository to your local repository, which is what we will do now.

If you enter
{{{
git remote -v
}}}
you get a list of all registered remote repositories. It should output something like this:
{{{
origin	https://bitbucket.org/your-login/vgo-boids-student/wiki (fetch)
origin	https://bitbucket.org/your-login/vgo-boids-student/wiki (push)
}}}
It is important that the URLs shown contain **your** login, and not `fvogels`.
If it contains `fvogels`, you cloned the wrong repository and you will have to fix this.

To add an extra remote, write
{{{
git remote add domain https://bitbucket.org/fvogels/vgo-boids-student.git
}}}

Asking for a list of remotes again
{{{
git remote -v
}}}
should yield
{{{
origin	https://bitbucket.org/your-login/vgo-boids-student/wiki (fetch)
origin	https://bitbucket.org/your-login/vgo-boids-student/wiki (push)
domain  https://bitbucket.org/fvogels/vgo-boids-student/wiki (fetch)
domain  https://bitbucket.org/fvogels/vgo-boids-student/wiki (push)
}}}
If that is not the case, ask for help.

== Receiving updates
Each time you want to get domain updates, you will have to enter the following command:
{{{
git pull domain master
}}}
If all goes well, Git will print out which files have been updated.
There are two reasons why pulling might fail:

* Git complains it would have to overwrite files: this means you haven't committed your changes yet.
* Git says there are conflicts that need to be resolved manually. Hopefully, this does never happen,
  otherwise you will need to fix these conflicts first, `git add` these files and `git commit`.
  If needed, ask for help. **DO NOT TRY TO FORCE YOUR WAY THROUGH** by ignoring the conflicts:
  this will only make things worse.