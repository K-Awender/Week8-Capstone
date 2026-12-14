# Name: Korbin Awender
# Course: CSCI 130
# Assignement: 8 Capstone
# Date: 12/12/2026

Part 2.2
    The final layer does not use an activation function because this is a regression problem rather than a classification problem. The goal is to predict a numerical value, so the network must be able to output any number. In classification models, a softmax activation is used to convert outputs into probabilities for different classes. That would not make sense for predicting daily volume. Leaving the final layer without an activation function allows the network to produce continuous numerical predictions.

Part 3.1
    When I increased the size of the network from 32 and 16 neurons to 128 and 64 neurons, the MAE improved slightly from 6.56 to 6.51. The improvement was very small, which suggests that the original network was already large enough to capture the patterns in the data. Since this dataset is relatively simple, adding more neurons did not provide a major benefit. The larger network had more capacity, but there was not much additional information available for it to learn.

Part 3.2
    The neural network without the weekday feature produced an MAE of 14.74. This result was very close to the linear regression model that used only time, which had an MAE of 14.58. Both models performed much worse than the versions that included the weekday information. This demonstrates that knowing the day of the week was far more important than using a more sophisticated model. The network could not learn a weekly pattern when that information was not included in the inputs.

Part 4.1 
    The neural network technically achieved the best result with an MAE of 6.56, and the larger network achieved 6.51. However, both were very close to the improved linear regression model, which had an MAE of 6.59. The differences between these models were less than one tenth of a point. Since the noise floor for the data is around 6.4, the improvement is extremely small and may not be meaningful in practice. Although the neural network won by a small margin, the results suggest that it did not provide a significant advantage over the simpler regression model.

Part 4.2
    The results show that the features mattered more than the model itself. When the weekday feature was included, both the neural network and the improved linear regression achieved MAE values around 6.5 to 6.6. However, when the weekday feature was removed, the neural network's MAE increased dramatically to 14.74. This was similar to the performance of the linear regression model that used only time as an input.

    The neural network was much more sophisticated than the linear model, but it could not overcome the lack of useful information. Once the weekday feature was provided, even the simpler model was able to capture most of the important pattern in the data. This suggests that feature engineering and understanding the data are often more important than choosing a more complex algorithm.

    On a real project, I would spend more time understanding the data and identifying useful features before trying increasingly complex models. A better model cannot compensate for missing information, but good features can help even simple models perform well.

part 4.3
    The forecasting problem in this capstone was very different from the image-classification problem in Assignment 5. In the forecasting dataset, the relationship between the inputs and outputs was fairly simple. Once the day-of-week information was included, a linear model was already able to capture most of the pattern. As a result, the neural network had very little room to improve the predictions.

    The image-classification problem was much more complex. Images contain thousands of pixel values and complicated visual patterns that are difficult to describe manually. The CNN was able to automatically learn useful features from the images, which gave it a significant advantage over simpler approaches. I would reach for a neural network when dealing with complex data such as images, audio, or text where important patterns are not obvious. For simpler problems with clear relationships between variables, a basic statistical or regression model may be just as effective while being easier to understand and maintain.
