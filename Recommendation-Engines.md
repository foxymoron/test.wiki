## Recommender systems at Netflix 
span various algorithmic approaches like 
- reinforcement learning
- neural networks
- causal modelling
- probabilistic graphical models
- matrix factorization
- ensembles
- bandits

## What is a Recommendation System?
Its a filtration program whose prime goal is to predict the “rating” or “preference” of a user towards a domain-specific item or item.

### What are the different filtration strategies?
- Content-based Filtering
- Collaborative Filtering

#### Content-based Filtering 
Recommend products that are similar to the ones that user has liked in the past.
Only concerned user's data influences recommendation.

Disadvantages
- Different products do not get much exposure to the user.
- Businesses cannot be expanded as the user does not try different types of products.

#### Collaborative Filtering 
Combine user's behaviour & compare/contrast with other users.
History of all users important.
Interaction of all users with items influences recommendation.

2 Types
- User-based Collaborative Filtering
- Item-based Collaborative Filtering

#### User-based Collaborative filtering 
Find users that have similar past preference patterns.
Recommend items liked by similar users which concerned user has not yet encountered.

Disadvantages
- People are fickle-minded. Taste change from time to time. Algorithm picks initial preference, 2 similar users may not be similar anymore.
- More users than items. Difficult to maintain large matrices, needs re-computations regularly.
- Shilling attacks: Fake users profiles w/ biased preference patterns can manipulate key decisions.

#### Item-based Collaborative Filtering
Find similar items/movies instead of users.
Find every pair of items that were `rated/viewed/clicked/liked` by the same user.
Measure the similarity of those `rated/viewed/clicked/liked` across all users who `rated/viewed/clicked/liked` both.
Finally recommend them based on similarity scores.

Advantages over User-based Collaborative Filtering:
- Unlike people’s taste, movies don’t change.
- There are usually a lot fewer items than people, therefore easier to maintain and compute the matrices.
- Shilling attacks are much harder because items cannot be faked.

Code:
- https://github.com/So-ham/Movie-Recommendation-System/blob/main/movie-recommendation.ipynb

References: 
- [Recommendation System: Item-based Collaborative Filtering](https://www.analyticsvidhya.com/blog/2020/11/create-your-own-movie-movie-recommendation-system/)
- [Recommendation System: Matrix Factorization](https://towardsdatascience.com/recommendation-system-matrix-factorization-d61978660b4b)
- https://builtin.com/data-science/recommender-systems