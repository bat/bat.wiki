 1. Unless features crucially depend on each other, develop them in
    separate branches
 2. Start from the current development version in github/bat,  `git
    checkout master && git pull`
 3. Create a feature branch `git branch feature`
 4. Code and make small coherent commits. 
 5. When you want to backup your work, do this in your own repo `git push --set-upstream
    yourGithubRepo feature`
 6. Once ready to merge, send a pull request to the other developers via github. If you have work-in-progress commits, use `git rebase -i` to clean them up. When your branch should get into master, every commit should pass `make distcheck`. This way bugs can be found more easily through bisection.