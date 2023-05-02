# Mirko's summary
This sprint I mostly worked on a profanity filter to censor rude words and language. 
There were a few subtleties that meant debugging the algorithm multiple times (for instance to censor bad words with capital letters or punctuation inside etc).
I realized one of my sprint tasks this sprint was impossible due to some implementation details: indeed Firebase cannot filter on arrays directly, only array elements. However, cuisine/allergy/diet types were all variable sized arrays so this was not possible. 
Otherwise, this sprint went rather smoothly.