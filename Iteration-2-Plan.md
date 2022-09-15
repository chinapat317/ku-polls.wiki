# Goal  
After Iteration 2 each poll question can set end date for voting which make that poll question unable to voted anymore. At ***localhost:port*** page now will redirect visitors to polls index page instead.
#Feature
* Each poll question will now able to set end of published date. Voters can't vote after ending date.
* Visitors can view results without voting.
* Question's detail page now has button to return to index page.
* In result page, No **vote again** button anymore.
# Tasks  
> [for taskboard](https://github.com/users/chinapat317/projects/2/views/5)
1. Create Iteration 2 Plan wiki page and taskboard in project. 
1. In the Question class, add an end_date attribute that is the ending date for voting.
1. In the Question class, add two methods.
   * **is_published** returns True if current date is on or after question’s publication date.
   * **can_vote** returns True if voting is allowed for this question.
1. Create unit tests for **is_published** and **can_vote**.
1. If visitors navigate to a poll detail page when voting is not allowed, redirect them to the polls index page and show an error message on the page.
1. If visitors go to the base URL of the web site, such as ***http://localhost:port/***, redirect them to the polls index page.
1. Allow visitor to view results without voting.
1. Improve navigation between pages.
   * On the polls detail page, add a “Back to List of Polls” link so person can go back without voting.
   * Remove the “Vote again” link.
1. Improve the appearance of voting results page.
   * Make the votes align in a column and omit the word ***votes*** after the count.
   * Remove the bullets.