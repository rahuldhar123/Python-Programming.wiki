                                       **Lab Assignment-2**

**Team Members:**

Rahul Dhamerla: 8

Ramya Boyapati: 6

**Youtube:** [Video Link](https://www.youtube.com/watch?v=qHPfKC7IjwA&t=24s)

**Introduction:** 

In this lab assignment, we have implemented several deep learning tasks like text and image classificatn based on regression,CNN and LSTM. As we faced some issues in the laptop with memory, we have choosed google colab and executed. 

**Objective:** To implement below concepts:

1. Implement the Linear Regression with any data set of your choice except the datasets being discussed in the class or source code. 

a. Show the graph in TensorBoard

b. Plot the loss and then change the below parameter and report your view how the result changes in each case

a.learning rate

b.batch size

c.optimizer

d.activation function

2. Implement *Logistic Regression with any data set of your choice.

a. Show the graph in Tensor Board

b. Show the Loss in Tensor Board

c. use score=model.evaluate(x_text,y_test)and then print(‘test accuracy’, score[1])to print the accuracy.

d. Change three hyper parameter and report how the accuracy changes.

3. Implement the text classification with CNN model on Spam text classification data set or Reuters data set.

4. Implement the text classification with LSTM model on Spam text classification data set or Reuters data set.

5. Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results.

6. Implement the image classification with CNN model, with a new data set which is not used in the class.

**Requirements:**

1. PyCharm IDE
2. Python 3.7
3. Google Colab

**Approaches/Methods:**
 
**WorkFlow:**

**Task-1:** 

For Linear Regression, we have used boston_housing dataset and showed the graph in tensorboard and plotted the loss by changing parameters like learning rate, increasing batch_size and using different optimizers like SGD and activation functions like Sigmoid,Softmax etc.

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.4.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.5.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.6.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.7.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.8.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/1.9.PNG)

**Task-2:** 

For Logistic Regression, we have used 'heart' dataset and showed the graph in tensorboard and plotted the loss by changing parameters like learning rate, increasing batch_size and using different optimizers like SGD and activation functions like Sigmoid,Softmax etc.

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.2.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.4.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.5.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.6.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.7.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.8.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/2.9.PNG)

**Task-3:** 

For text classification with CNN model, we have spam dataset. 

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/3.1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/3.2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/3.3.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/3.4.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/3.5.PNG)

**Task-4:** 

For text classification with LSTM model, we have used spam dataset.

**Observation:** 

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/4.1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/4.2.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/4.3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/4.4.PNG)

**Task-5:**

Accuracy for text classification with CNN model is : 98%

Accuracy for text classification with LSTM model is : 99%

The accuracy for LSTM model is higher compared to CNN model because we are dropping the features recurrently and due to cell state. LSTM is slow for which it gives different accuracies for each time the text is given as input, where it trains for each continuous text data feed. So, LSTM model is better for text classification compared to CNN.

**Task-6:**

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/6.1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/6.2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/6.3.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-2/screenshots/6.4.PNG)

**Contributions:**

Both of us contributed equally in the documentation and helped in search of datasets.

**Rahul Dhamerla:**

Implemented logistic regression, text classification with CNN model and image classification with CNN model.

**Boyapati Ramya:**

Implemented linear regression, text classification with LSTM model.

**Conclusion:**

We have understood and implemented the above mentioned concepts and created linear and logistic regression and evaluated the loss and accuracy and plotted them in tensorboard.