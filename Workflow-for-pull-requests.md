### Pull request workflow

In this example our issue is 216 and our branch and version will be `issue216`.


First push the issue216 branch to github.
```
$ git status
  On branch issue216
  nothing to commit, working tree clean

$ git push origin issue216
```


### Creating a pull request.  

1.  Go to github and navigate to the [service repository](https://github.com/babybunny/rebuildingtogethercaptain).

2.  In the "Branch" menu, choose the branch `issue216`.

3.  To the right of the Branch menu, click `New pull request`.

4.  Select the branch you want to compare against the base branch.
    ```
    base: service ... compare: issue216
    ```

5.  Type a title and description for your pull request.
    If you tested your version on the endpoints branch, include the version-specific URL in comment section.
    See [Deploy and test cycle](https://github.com/babybunny/rebuildingtogethercaptain/wiki/Workflow-for-fixing-a-bug#deploy-and-test-cycle) for more on deploying to the endpoints branch.

6.  Click `Create pull request`.


### Requesting a pull request review.


1.  Click [Pull requests](https://github.com/babybunny/rebuildingtogethercaptain/pulls) under the main repository name.

2.  Select your pull request which should be at the top of the list.

3.  To request a review from a suggested person, in the right sidebar under `` Reviewers`, click `Request`.
