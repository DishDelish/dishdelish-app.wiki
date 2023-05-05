# Zhang Chi (Scrum master)
During this sprint, I added new functionalities, including the "take a photo" option and an authentication check, to the recipe uploading page which completed that feature. Other than that I also added an expandable card to the recipe page to display the nutritional facts of the recipe. Those sprint tasks were done quite smoothly as I am more familiar with the tech stack and working with other teammates.

The only different thing is that I am the scrum master for this sprint, so I have the additional responsibility to keep track of the team-wise progress. It actually made me clearer about what each of us is doing and how far are we from the final app.

# Overall team
The goal of this sprint is to finish as many half-done features as possible. In the beginning, we plan to finish features including displaying recipes, uploading recipes, filtering, nearby help, and the home page. In the end, most of the features are finished and only have the filtering feature and nearby help feature missing some frontend integration. And what's left can be very quickly finished in the future as other major features are either finished or about to be finished more manpower can be spent on them.

As a team, we work well and very smoothly. :)

The plan for the next sprint (sorted by priority) will be offline mode, nearby help, filtering on recipes, integrating profanity filter to comments, recipe suggestions, and UI improvements.

# Mirko's summary
This sprint I mostly worked on a profanity filter to censor rude words and language. 
There were a few subtleties that meant debugging the algorithm multiple times (for instance to censor bad words with capital letters or punctuation inside etc).
I realized one of my sprint tasks this sprint was impossible due to some implementation details: indeed Firebase cannot filter on arrays directly, only array elements. However, cuisine/allergy/diet types were all variable sized arrays so this was not possible. 
Otherwise, this sprint went rather smoothly.

# Eylül 
For me this sprint was about completing the features available to a user in the recipe page by finally connecting them to the database. This was not a very smooth process. Before, we were using our local mock recipes so the very first time I tried doing everything from scratch, (uploading a recipe via our app, fetching it from database and displaying it) I have encountered several errors which took some time before I can finally see whether my integrated features work. I had many problems refactoring the RecipeActivity tests so that they work with this new database integrated features, some of them were solved with the help of my teammates but there are still some that I couldnt figure and which I am hoping to complete in the next sprint.

# Bilal
This sprint I worked on the home page of the application where some random recipes are fetched from database and displayed. I encountered some problems while fetching recipes from database and testing my code. Fetching problem was due to "corrupt" recipes which were added manually (not through uploading feature of the application) to the database, and a short discussion with Eylul helped me solve this problem. The testing problem was due to some dependency incompatibilty which were solved at the end by the help of Eylul jan. Overall I managed to accomplish the tasks I planned for this sprint.

# Filip
This sprint I worked on finalizing the nutritional value fetching from a public API. I refactored previous tests and added new ones, which took a lot more time than expected. I also made some changes to the Recipe and Ingredient classes so they can correctly store nutritional information. Then I worked on storing recipes in the database, in particular finding a way to store them only once we fetch all the nutritional values from the API, so that they can be stored together with the recipe in the database. This was done using a callback. Lastly I made a small change when choosing an ingredient when uploading a recipe, to make it more user-friendly. Overall I think I finished what I wanted to this sprint.

# Elias
This sprint I worked on the nearby help function, and I did quite good progress I think. I managed to implement the map showing nearby help as well as to implement some Firebase Cloud Functions to be able to answer to help requests using push notifications. I spent a bit more than the required hours on coding this sprint, but since I did much less in the last sprint, that seems fair to me. I also had some problems with the CI failing more or less randomly, that I might have to investigate a bit further for next sprint to make sure CI doesn't randomly fail sometimes.