# Filip (Scrum master)
During this sprint, I worked on the activity that will contain all "Cook Now" features. Initially, I tried to implement it using a "sliding view", so it would be easier to use for the users. However, this introduced problems once I tried to integrate the fragments from my teammates (ingredient checklist and steps of the recipe), so I had to remake the activity to instead have buttons for navigation. Unfortunately, large portion of my time went to testing the initial sliding view activity, but I managed to finish my tasks anyway.

# Overall team
This sprint the team worked on creating the "Cook Now" feature, as well as finish any remaining features that we're uncomplete. We finished the Cook Now feature, however there can be some UI improvements that should be tackled next sprint. Apart from that, an offline mode has been added for displaying any previously seen recipes, as well as your favorite recipes. The language filter and the possibility to reply to comments have also been added. Overall, I think this sprint went pretty smoothly, however we did encounter some problems with the CI when trying to merge everyones branches.


# Mirko's Summary

This sprint I worked on the design of an algorithm to suggest recipes to the user based on their preferences. 
After doing some research on common algorithms for this task I found they were too complex to implement here so I designed my own simpler version.
Some debugging difficulties and integration to UI seems more challenging than it should be.

# Zhang Chi

This sprint I mainly worked on the fragment to display the step and the timer fragment of the new feature, cook-now. In general, all the tasks were done smoothly as they are similar to what I have done before. However, I spent more time on writing tests than I expected, and still having some problem mocking the ViewModel in fragments.

As this is the last sprint that I am physically with my teammates, I would like to express my immense gratitude to my teammates and my coaches, Daniel and Yugesh! :D It has been a memorable and meaningful journey with you!

# Elias

This sprint I worked on improving the nearby help fragment, by allowing people to ask for and offer specific amounts of an ingredient. Also I enabled the offline functionality for the firebase database and making sure favorite recipes are always available locally.
I encountered some problems with the offline functionality for testing, that even with searching online I couldn't find a fix, so I decided to not activate offline functionality in the automatic tests, since it only consists of a few lines of code and can be tested manually. Other than that I didn't run into any big problems.

# Bilal
This sprint I worked on the ingredient checklist of DS. The time estimation was almost correct except the logic implementation which took a bit more than estimated. I encountered some difficulty while testing on CI and then I asked on discord and it was resolved but it was time consuming. Overall I managed to accomplish all my tasks for DS.

# Eylül
This sprint I mainly worked on adding the reply functionality to the RecipeActivity and did a bunch of other small tasks with my remaining time. 
My test coverage was pretty low at the end of last sprint, I had some problems testing the database integrated features. So I also worked to improve this but UI tests and CI problems were strange and time-consuming. At the end I managed to finish my tasks and increase my coverage, there is just one bug with reply display I need to fix in next sprint.