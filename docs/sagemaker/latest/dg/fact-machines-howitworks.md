

# How Factorization Machines Work

The prediction task for a Factorization Machines model is to estimate a function ŷ from a feature set x<sub>i</sub> to a target domain. This domain is real-valued for regression and binary for classification. The Factorization Machines model is supervised and so has a training dataset (x<sub>i</sub>,y<sub>j</sub>) available. The advantages this model presents lie in the way it uses a factorized parametrization to capture the pairwise feature interactions. It can be represented mathematically as follows: 

![An image containing the equation for the Factorization Machines model.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/FM1.jpg)


 The three terms in this equation correspond respectively to the three components of the model: 
+ The w<sub>0</sub> term represents the global bias.
+ The w<sub>i</sub> linear terms model the strength of the i<sup>th</sup> variable.
+ The <v<sub>i</sub>,v<sub>j</sub>> factorization terms model the pairwise interaction between the i<sup>th</sup> and j<sup>th</sup> variable.

The global bias and linear terms are the same as in a linear model. The pairwise feature interactions are modeled in the third term as the inner product of the corresponding factors learned for each feature. Learned factors can also be considered as embedding vectors for each feature. For example, in a classification task, if a pair of features tends to co-occur more often in positive labeled samples, then the inner product of their factors would be large. In other words, their embedding vectors would be close to each other in cosine similarity. For more information about the Factorization Machines model, see [Factorization Machines](https://www.ismll.uni-hildesheim.de/pub/pdfs/Rendle2010FM.pdf).

For regression tasks, the model is trained by minimizing the squared error between the model prediction ŷ<sub>n</sub> and the target value y<sub>n</sub>. This is known as the square loss:

![An image containing the equation for square loss.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/FM2.jpg)


For a classification task, the model is trained by minimizing the cross entropy loss, also known as the log loss: 

![An image containing the equation for log loss.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/FM3.jpg)


where: 

![An image containing the logistic function of the predicted values.](https://docs.aws.amazon.com/sagemaker/latest/dg/images/FM4.jpg)


For more information about loss functions for classification, see [Loss functions for classification](https://en.wikipedia.org/wiki/Loss_functions_for_classification).