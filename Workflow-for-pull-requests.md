
### Submit a pull request.

Once you are ready to have your code reviewed by the master developer, it's time to submit a pull request.

In this example, the issue is 216 and my branch is issue216.



#### 1.  Deploy your version to the endpoints branch.
Use the following command to deploy to the endpoints branch:

```
$ gcloud app deploy --no-promote --version issue216 app.yaml
```
Make note of the target url that prints out in your terminal.

#### 2.  Push your local branch to GitHub for review.

In this example, I am pushing my local branch, issue216 to GitHub.
```
$ git status
  On branch issue216
  nothing to commit, working tree clean

$ git push origin issue216
```

 
#### 3.  Go to GitHub: [rebuildingtogethercaptain-pull-request-section](https://github.com/babybunny/rebuildingtogethercaptain/pulls)


#### 4.  Click:  `New pull request`

 
#### 5. In the drop-down select the branches you want to compare.


Always select master as the base branch. *- The branch we want our changes to be compared against.*   

#####  base: `master` ... compare: `<my_issue_branch>`
      


#### 6.  Comment Section.

Include the target url from step 1 in the comment section.  This allows the developer to see the effect of the changes while reviewing your code.


#### 7.  Click: `Create pull request`
