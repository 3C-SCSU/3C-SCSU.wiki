## Official Documentation
https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches
https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request

## Create and Operate a Branch
1. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)

    * typically your branch will have a name corresponding to the feature you are implementing
    * If you are working on a particularly larger issue, you may want to create a subbranch and then create working branches from the subbranch

3. Commit your Changes (`git commit -m 'Added some AmazingFeature'`)
    * a commit is like a save state, and different versions of the code can be accessed by reverting to different commits
4. Push to the Branch (`git push origin feature/AmazingFeature`)
    * this allows other developers to access the code changes you made locally
5. Open a Pull Request and select a reviewer from the list of Collaborators.
    * an approved and merged pull request will integrate your commits into the parent branch


## Alternative branch creation: 

Create a branch on Github: 


<img src="https://github.com/3C-SCSU/3C-SCSU/assets/71792574/38549a9c-e1a5-418b-a781-3f1de7b50155" width="600">

Pull locally to find the new branch (From inside the local copy of the cloned repository)  <br/> 

          git pull  

Change to the new branch with <br/> 

       git checkout <new-branch-name>  