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