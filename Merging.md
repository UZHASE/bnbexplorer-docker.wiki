The process of merging pull requests.

# Frontend
Our git workflow included a ```main``` branch, a development ```dev``` branch, and for features or fixes we used additional branches, labelled ```features/...``` or ```fixes/...```.
After an aforementioned fix or feature was done, a pull request was created to merge into ```dev```. In doing so, the CI pipeline would run and provide the necessary quality checks. This way the person assigned to review the pull request had a more informed basis on if the pull request would break the development branch, or if it contained bugs or code smells. After these checks ran, the pull request could be accepted, thus, merged into ```dev``` or additional changes could be requested, which would lead to further commits on the branch to merge, hence repeating the procedure.

After a meaningful step has been made, the development branch was pull-requested into the ```main``` branch, hence quality checks were made again and a review was requested. 

Moreover, urgent changes were branched from ```main``` into ```hotfixes/...``` and directly pull-requested into main, where checks ran, and after a successful merge, the hotfix would also be applied to the ```dev``` branch.

However, in the frontend part of the application, we often applied a `pair-programming` approach, thus,
some deviation from the scheme did occur from time to time, since both involved parties were already up to date with the changes, making the pull-request more of a formality than an actual review, as the code review was done in conjunction with both parties before doing the commit.




# Backend
The applied git workflow for the backend project involved a `main` branch, which comprises the production-ready version and a `dev` branch, which is the development branch where different features are integrated.  
To develop a new feature, we would usually create a dedicated `feature` branch off `main`, and started working. When the feature was done it was merged into `develop`, which in turn would trigger our CI pipeline to build the project, run the test suite and perform static code analysis through Sonarcloud. That way, we had appropriate quality checks even before creating a pull request on `main` and if needed, could apply the Sonarcloud feedback early on in the development phase. Once the feature was developed and successfully passed all quality checks, a pull request was opened to merge the `feature` branch into `main`. Upon pull request creation, all aforementioned quality checks were automatically executed again, such that the reviewer had a quick overview on the code quality of the new code. Once the reviewer approved the pull request and it was successfully merged, the whole CI/CD pipeline was run and finally, the new version was automatically deployed.  
Similarly for bugfixes, we also created a dedicated `bugfix` branch and would apply the same steps again.  
Before developing a new feature, we extensively discussed how to implement a given feature, such that we already knew exactly what to expect for its pull request. This discussion would usually happen after our weekly standup meeting. Consequently, pull request reviews were mainly there to detect bugs.