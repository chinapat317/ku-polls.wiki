# Goal
After Iteration 1 web application should be able to does all features in this iteration and able to enter from outside of local network.   
# Features  
* Display a page show a list of available poll questions
* The publish date can be set on the poll question and question will be available after published date.
* Each poll question has a link to it's page and show all choice available for vote.
* Voter can vote by select choice and click vote button and vote of that choice will increase by 1.
* Voter can see the total vote of each choice.
* Poll questions and choices are save in database after create.
* Poll questions can be created by admin page.
# Tasks 
> [For task board](https://github.com/users/chinapat317/projects/2/views/2)
1. Create a task board on Github for this iteration and enter tasks.
1. Create a polls application with Question and Choice model classes. 
1. Design the UI and navigation.
   * Homepage (index) deisplays a list of polls questions with link to each question.
   * Question detail page displays poll question and list of choices with a way of selecting a choice.
   * Results page displays vote totals for a particular question, with navigation links.
1. Implement the view for home page and start of question detail page
1. Implement a web form for question detail page, and back-end to handle the form submission and record a vote
1. Write Unit Tests.
   * Test that question is not displayed before published date.
   * Test that question is displayed after the published date.
   * Test that index page displays correctly even if no poll questions available
   * Test that "votes" are counted correctly.
1. Add CSS styling.
1. Add at least 2 interesting questions to the application.
# Evaluation Criteria  
1. Application runs, displays list of current poll questions.
1. User can select a poll question, see a list of choices, select a choice, and submit his choice. His selection is added to the "vote" count for the selected choice.
1. After user submits his choice, application shows vote totals for each answer to a question.
1. Application passes all unit tests.
1. All navigation links work correctly.
1. Application has some CSS styling and text is easy to read.
1. Application has at least 2 interesting questions.
1. All code committed to Github on iteration1 branch and merged into master.  
# Retrospective Summary
* Learn to setup web application project by django.
* Learn to write module.py file in django
* Learn to create web template with HTML language.
* Learn to use shell to test manage.py.
* Learn to setup admin page and add user to web application by command line.
* Learn to use django test module.

