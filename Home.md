Welcome to the Clustering-user-topics-from-Twitter-dataset wiki!
Abstract
Tweets are short messages of maximum 140 characters that are used to share information on the web. They are particularly well-suited for real-time event content. They usually make trending topics because of the follow and re-tweet events available in twitter. It would be very informative to cluster topics that are related to each other. The main aim of this project is to extract the top topics that a user tweets about. This project has been implemented on the Arab spring dataset taken from Twitter.
1. Introduction
The main aim of this project is to cluster topics for each user in the Twitter dataset. The full dataset contains tweets from 5 different countries involved in the Arab spring. The attributes of each file are TweetID, text, user, time of publishing, latitude, longitude, location, geotag, publish mode and country.
1.1. Pre-processing
Since tweets can contain only 140 characters, and also since tweets have a very informal way of being written, any processing done on tweets have to be preprocessed to get better results. Here, basic text tokenization was performed where words are split on delimiters, special characters and smiley characters. Then I take the TweetID, username and the text and omit the other attributes since they are irrelevant for user topic extraction. There is a list of stop words that are removed from the tweets since they don't give any information. E.g. the, a.
2. Literature Survey
The initial approach I tried was, to use the author-topic model for documents. The author-topic model is a probabilistic model for exploring relationships between authors, documents, topics and words.
The LDA [1] (Latent Dirichlet Allocation) method to associate topics with keywords. But the main drawback of the LDA was, it was suitable only for large documents. Since the tweets are very small, the topics were not accurate. LDA is more useful when distribution over topics to content of individual documents when more words are observed.
3. Approach Used to cluster the tweets
For each tweet T, and a set of documents D, Ɵ represents the distribution of topics. Documents are represented by its topic Z and a set of words.
3.1. Vectorization
For every tweet, the tweet vector is found out by finding the word frequency for each word in the tweet. There is a set of stop words from which if a word is encountered in tweet T, the frequency for the word is 0 since they are not useful. A sample of the tweet vector is shown below.
MaxNasti 1 1 1 0 0 1 0 1 1 2
amitavakumar 0 1 1 0 1 1 0 0 0
SabzBrach 1 0 1 1 1 1 0 1 1 1 1 1 1
3.2. Normalization
Normalization yields better clusters for document vectors since the magnitude of vectors are not taken into account. For each non-zero tweet vector V, the normalized vector Nv is given as,
where ||u|| is the norm or length of u.
An example of a normalized tweet vector is shown below.
masri_7orr 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25 0.25
panderd 0.7071067811865475 0.7071067811865475
3.3. Similarity measures
Documents are often represented as vectors, where each attribute represents the frequency with which a particular term occurs in the document. Cosine similarity for 2 document vectors is given by the formula
cos(x,y) = (x.y)/|x||y|
Another document similarity measure that was used was the Extended Jaccard co-efficient which can also be used for document data.
It is given by
EJ(x,y) = (x.y)/|x|2+|y|2-x.y
For tweets, the cosine similarity measure gave better results than the extended Jaccard co-efficient.
3.4. K-means Clustering
To form clusters of topics from the tweets, I use K-means algorithm. The algorithm is shown below:
3.4.1. Choosing initial centroids and K value
For choosing the initial centroids, I generate k random vectors from the set of vectors. These points are chosen as the initial centroids. Choosing the k value is also an important factor in generating effective clusters. Here I have chosen K=25 since we need the top 25 topics for each user. Changing the K value gives different clusters and also gives purer clusters if the clustering is impure.
3.5. Post-processing
After the clusters are formed, there are some clusters where, for users, the number of tweets are notably less than the others. Some were empty clusters. Such clusters are removed since they do not usually represent useful information. Empty clusters or outliers are also removed when the number of tweets in a particular cluster are less than a threshold.
4. Results
The results are given as individual files for each user where each document contains the top 25 topics for each user. The topics are represented as a set of words and for each run of K-means, the clusters differ since the initial centroids are chosen randomly. A sample result is shown in the screenshot below. Each line represents a topic and the file is contains top 25 topics for the particular user.
4.1. Limitations & Future work
Since the initial centroids are generated randomly from the dataset, the centroids are different each time the k-means is run on the dataset. As a result, the topics generated are also different for each run of the k-means. The initial centroids problem can be solved by using either hierarchical or bisecting k-means. But again the hierarchical k-means will not be suitable for tweet topic detection since they tweets are very small in size and cannot be made into a hierarchy effectively. On the other hand, bisecting k-means is less susceptible to initialization problems.
Another drawback is that the K-means algorithm is very time consuming since the dataset is large and for K-means the whole dataset has to be iterated k times. The time complexity is O(I*K*m*n) where K is number of clusters, I is the number of iterations, m the number of data points and n is the number of attributes.
Figure: Sample output for a particular user
5. Conclusion
K-means clustering algorithm was used to cluster the user tweets and get the top 25 topics of each user. However, there were a few limitations as listed above.