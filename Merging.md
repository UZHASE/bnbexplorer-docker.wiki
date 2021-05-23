The process of merging pull requests.

# Frontend
Our git workflow included a ```main``` branch, a development ```dev``` branch, and for features or fixes we used additional branches, labelled ```features/...``` or ```fixes/...```.
After an aforementioned fix or feature was done, a pull request was created to merge into ```dev```. In doing so, the CI pipeline would run and provide the necessary quality checks. This way the person assigned to review the pull request had a more informed basis on if the pull request would break the development branch, or if it contained bugs or code smells. After these checks ran, the pull request could be accepted, thus, merged into ```dev``` or additional changes could be requested, which would lead to further commits on the branch to merge, hence repeating the procedure.

After a meaningful step has been made, the development branch was pull-requested into the ```main``` branch, hence quality checks were made again and a review was requested. 

Moreover, urgent changes were branched from ```main``` into ```hotfixes/...``` and directly pull-requested into main, where checks ran, and after a successful merge, the hotfix would also be applied to the ```dev``` branch.

However, in the frontend part of the application, we often applied a `pair-programming` approach, thus,
some deviation from the scheme did occur from time to time, since both involved parties were already up to date with the changes, making the pull-request more of a formality than an actual review, as the code review was done in conjunction with both parties before doing the commit.




# Backend (Cristian)