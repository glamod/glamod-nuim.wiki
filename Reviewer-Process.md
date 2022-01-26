1. Once the reviewer receives notification (`<developer> requested your review on: #<issue_number>`) that a pull request (PR) is ready for review, the reviewer should perform and submit a review, see [GitHub: Reviewing proposed changes in a pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/reviewing-proposed-changes-in-a-pull-request)
1. The reviewer should refer to the [Review checklist](#review-checklist) when reviewing
1. Once the developer receives notification that a review has been submitted, the developer should respond to each review comment:
   * if changes are made in response to a review comment, reply to the comment with a link to the commit containing the change
     * Changes can be committed to the branch and pushed at any time after the PR has been created; the PR will update automatically
     * The shortened SHA renders as a link automatically in comments, see [GitHub: Commit SHAs](https://docs.github.com/en/github/writing-on-github/autolinked-references-and-urls#commit-shas)
   * if no changes are made, reply to the comment to explain the reasons behind the decision not to make a change
   * the developer should not click the `Resolve conversation` button; only the reviewer should click this button when they approve the changes related to that review comment
1. Once the developer has responded to each review comment, the developer should re-request a review, see [GitHub: Re-requesting a review](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/incorporating-feedback-in-your-pull-request#re-requesting-a-review)
1. The reviewer should either:
   * approve the change related to the review comment by clicking the `Resolve conversation` button, see [GitHub: Resolving conversations](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/commenting-on-a-pull-request#resolving-conversations)
   * submit additional review comments
1. If the developer and the reviewer agree that responding to a review comment would create an excessively large or unrelated change (taking into consideration that smaller changes may not be worked on if the change is postponed), open a new [software task](https://github.com/glamod/glamod-nuim/issues/new/choose) to make the change
1. The above steps should be repeated until the reviewer has approved all changes
1. Once the reviewer has approved all changes, the reviewer should approve the PR, see [GitHub: Approving a pull request with required reviews](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/approving-a-pull-request-with-required-reviews)
1. Once the developer receives notification that the PR has been approved, the developer should [[Merge the pull request|Development-Workflow#merge-the-pull-request]]

## Review checklist
* General:
  * Do the changes:
    * address the issue linked to from the PR?
    * include new files? If so, have the Sphinx sources been generated?
    * require changes to the user guide?
    * require an entry to be added to `.gitignore`?
  * Have all checks on the PR passed? 
* Code:
  * Does the code follow the recommendations in the [[Developer Guide|Developer-Guide#code]]?
  * Has duplication of code been minimised?
    * Imagine that a change was needed in the future; how many places would the code need to be changed?
  * Are the arguments provided to functions, classes, methods, etc. appropriate given how the code is called?
    * Imagine the code was called using different arguments; how would the code handle this?
* Tests:
  * Do the tests follow the recommendations in the [[Developer Guide|Developer-Guide#tests]]?
  * Are the inputs used in the tests appropriate for the code?
  * Are all paths through the code tested appropriately?
* Documentation:
  * Do the docstrings follow the recommendations in the [[Developer Guide|Developer-Guide#documentation]]?
  * Do the docstrings correctly describe the code?
  * Are the description of any arguments clear and accurate?
  * Have the HTML pages been rendered correctly? Do all links work?
    * To build the documentation locally, see the [[Development Workflow|Development-Workflow#build-the-documentation-locally]].