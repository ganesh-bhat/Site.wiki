# Learning
Reference - [LinkedIn Learning reference](https://www.linkedin.com/learning/artificial-intelligence-foundations-machine-learning?u=2116705)

Based on kind of data available, algorithm is chosen and best strategy is made.

**Following are different approaches to machine learning**

## Supervised learning
You teach the machine rules and let it work ( like chess tutor )
- Some caveats
  - Need expert to teach machine

- Show different set of variables and known outcomes - called labelled sample data and correct output
  - Independent variables - input
  - Dependent variable - output
 
- Training data: Create training set/labelled data to make machine learn
- Test data: Machine applies it to test data set
- Feedback: You can provide feedback on how machine did
- Refinement: You make adjustment on how machine performed.

Labelled data - tagged with identifying information
this is the key difference between supervised and other forms of learning

**Following are supervised learning algorithms**
### Binary
- Example ( Spam/no-spam, not hotdog )
- Gives right/wrong answer, Ex: will stock market go up next week? will the hotel room booked next week etc.
- **Decision trees** used as one of the algorithm for binary decision making
  - You Identify predictor and match them to outcome
  - Root node, decision node, each decision node, there will be possible outcomes
  - You need to have clear path to get Yes/No outcome
  - Entropy - complex tree, takes too long to get to yes or no answer - difficult to arrive at decision using decision tree


### Multi-class
- Classify food item ( sandwich, drink or backed goods )
- K-NN  --- K-nearest neighbour / Lazy learning 
  - Put the learning data onto x & y axis and put the new data on the quadrant to see to which it is near to and classify.
  - Euclidean distance is used to identify the item belonging to group


### Regression
- Linear Regression

  - Tends to have continuous answer
  - Looks for trends
  - How many rooms are likely to be booked in hotel ( ex: 40-50 rooms as answer )
  - Linear Regression - shows trends and helps to predict 
    - Making trendline with x-y axis plot is important aspect
    - Can predict future behaviour 

### Bayesian algorithm
- Based on conditional probability - one thing picks up on another thing happening
- Naive Bayesian
  - Used for Binary or Multi-class classification


## Unsupervised learning
- Usually cluster the data
- Learn by observing alone, it may not know rules ( like watching chess without tutor )
- Learning and improving by trial and error
- Multi-class classification - data classification into different classes
- Need access to massive amount of data

- Some caveats
  - Need access to lots of data and high quality data

### K means clustering
Automatically machine clusters the data based on observation. This is different from supervised learning KN.
Sometime machine can come up with its own category based on the data, there is no fixed cluster size.

- Problems when: 
  - High overlap of data
  - Sensitive to outliers
  - Scaling is an issue, 
  - Gives instant result



## Semi-supervised learning
Combination of Supervised and unsupervised learning

- When other approaches have difficulties solving your challenge, use this.
- Inductive learning
- First train the machine with known labelled data and then allow it to observe the data to come up with its own classification.
- Transductive learning
- These might lead to lots of error


## Reinforcement learning
Let machine iterate and continuously learn and make its algorithm better
QLearning - can avoid learning on large data set, instead it can change the state of environment and get reward to improve the quality. Google goGame alpha uses this.

( This is a promising field )


## Some terminologies
Finding difference between prediction and outcome is done using following 
- Bias - gap between predicted value and actual outcome
- Variance - when predicted values are scattered all over place

***

- Underfitting - low complexity, but doesnt give results ( not capturing enough data )
- Overfitting - very complex, difficult to learn

***
- Singal - something that can be used to make accurate predictions, capture as much as signal as possible.
- Noise - natural variance in the data that might not offer any insights




## Challenges in machine learning
- without interesting questions, you cant come up with good algorithm - Ask Interesting questions
- Keep them separate - Training data vs testing data
- Don't spend too much time to choose algorithm - Time investment

