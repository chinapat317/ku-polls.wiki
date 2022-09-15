#Goal  
After Iteration 2 each poll question can set end date for voting which make that poll question unable to voted anymore. At localhost:port page now will redirect visitors to polls index page instead.
#Feature
* Each poll question will now able to set end of published date. Voters can't vote after ending date.
* 
#Tasks  
1. Create Iteration 2 Plan wiki page and taskboard in project. 
1. In the Question class, add an end_date attribute that is the ending date for voting.
1. In the Question class, add two methods
   * **is_published** returns True if current date is on or after question’s publication date.
   * **can_vote** returns True if voting is allowed for this question