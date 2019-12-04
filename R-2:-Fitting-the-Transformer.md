Now that we have split our data into training and testing, we fit the transformer using these commands:
```R
interaction.transformer<-interaction.fit(train.test.splits$X.train,train.test.splits$y.train,max_train_test_samples = 1000L, mode_interaction_extract = sqrt(ncol(train.test.splits$X.train)))
```

Where _max_train_test_samples_ decides how many samples to use to train and evaluate the SHAP model, _mode_interaction_extract_ indicates how many top interactions to select, in this case it is the square root of the number of features; setting this option to 'sqrt' will automatically extract that number of interactions; selecting "knee" performs some automated selection based on how these interaction scores drop off.


This _interaction.transformer_ object now contains key information for generating a new design matrix for our sample. Let's generate new design matrices from our old ones using this transformer:
```R
X.train2<-interaction.transform(interaction.transformer,train.test.splits$X.train)
X.test2<-interaction.transform(interaction.transformer,train.test.splits$X.test)
```

These new design matrices contain the relevant new interactions that resulted from the model building approach. We can also check out the pertinent interactions extracted as such:
```R
interaction.transformer$all_interaction_shap_scores[order(-interaction.transformer$all_interaction_shap_scores[3]),][1:10,]
```

Now that we have transformed the data, let's see how well a logistic regression model would perform on this new design matrix as compared to the original.