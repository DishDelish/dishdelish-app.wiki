# Mirko's sprint summary
This sprint for me was about getting a first working version of the database. 
This took more time as my initial ideas of writing an adapter class to convert a Recipe object to a JSON string and vice versa turned out to be obsolete since Firebase already provided the functionality. 
Moreover, using the Firebase functionality was far from a trivial task: debugging took a long time and the Recipe class had to be refactored a few times in the process. 
Writing tests took a long time too as we needed to bring the test coverage up.  

# Overall team 
As opposed to the last sprint, the team started working together and collaborating as soon as the sprint started, which enabled us to get a head start on the work to be done during this sprint. 
A few members were blocked by another member's tasks but in general this problem was quickly solved. 
As the tools and libraries we use are still relatively new to us, implementing some features made us realize the refactoring of base classes such as the Recipe class was needed. 
The team has also improved the quality of the pull request reviews. 

# Elias
This sprint I heavily underestimated the work needed to get simple push notifications working, as I thought almost everything would be handled by the Firebase library, but instead I had to implement a user database additionally to the one built into Firebase Authentification in order to save the device tokens for each user. Also the tests for the favorites activity took a bit longer than planned since I had some weird firebase errors in the tests that I had to resolve.
Therefore I wasn't able to finish some of my other tasks, which I will tackle in the next sprint.

# Filip
For the second sprint, I worked on slightly expanding the recipe fetching functionality and adding more tests as well as adding a WebAPI to auto-complete ingredient queries of the user. 
I think I overestimated how much time expanding the recipe fetching would take, however instead I worked on some refactorings the team needed and that would make the code cleaner in general. Initially, implementing the basic functionalities of the WepAPI was straightforward using Retrofit, however I ran into a lot of issues when writing tests. I initially tried to make a "mock API", but it wasn't able to completely test a failing API call. Instead, I opted to use Mockito, which simplified the process and allowed me to test most of the API code. 
In the next sprint, I will need to coordinate with others to implement the autocomplete into our app, as well as make any necessary changes so it's usable.

# Zhang Chi
This sprint I underestimated the workload and spent a lot more time to complete the tasks. I finished improving the UI for the uploading page, adding a new review pop up to it, and also writing test cases for both fragments.

The UI improvements involve both cosmetic changes and adding responsiveness. I realised that the uploading page was not responsive when the UI tests cases passed on my local machine but failed on Cirrus CI, very likely it is because the emulator on CI has a different screen size from the one that runs on my local. After realising that, I had to apply changes to the whole page to make it responsive, which took me a lot of time.

The integration with FireBase was planned to be changed to use the APIs provided by our database class, but the APIs were not ready yet so it is postponed to the next sprint.

To control the time spent within a reasonable range, I think next time I will move some low-priority tasks to the next sprint when an unexpected blocker appears and takes up a lot of time.

# Eylül
This sprint, I worked mostly on adding more functionalities to the recipe view skeleton I created last sprint. I was hoping to integrate some of the features in the recipe view with the database but the necessary methods are not available yet so I did what I can at the moment and database part is postponed to next sprint. I did another task with the remaining time. There were some issues with CI due to some resource and layout files. I fixed it with the help of Zhang Chi but it stil took some time. Overall, I managed to finish my tasks this sprint but finding a way to test some UI components was a little time-consuming.

# Bilal
During this sprint I worked on adding filtering menu which allows users to filter recipes according to cuisine types, allergies and diets. I heavily underestimated the time for one of my tasks. I spent much more time than estimated on creating proper layout for the filtering menu. I managed to accomplish my tasks but they were more time consuming than the previous one. The filtering task is not yet completely finished (for e.g. prepartion time is not yet implemented, because the backend logic was not yet implemented). 
