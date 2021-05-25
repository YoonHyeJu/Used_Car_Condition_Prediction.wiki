Welcome to the Used_Car_Condition_Prediction wiki!

# Objective
when buying a used car, to predict the car's condition with various information of used cars

# Data Preprocessing

First, I removed the outliers that existed in the data set. 

<img src="https://user-images.githubusercontent.com/44489165/119504691-2dc4ea80-bda7-11eb-92e6-52c99781d9d3.png" width="90%">
<img src="https://user-images.githubusercontent.com/44489165/119504703-30bfdb00-bda7-11eb-8b55-bbe309072874.png" width="90%">


And then dealt with missing values.
The arrangements are as follows.
<img src="https://user-images.githubusercontent.com/44489165/119504716-33223500-bda7-11eb-98dd-c426be0878d3.png" width="90%">

As a result of missing value processing, the data set was reduced from rows of 162541 to 127223.
<img src="https://user-images.githubusercontent.com/44489165/119504727-35848f00-bda7-11eb-8705-8d60c8144af8.png" width="90%">

After dealing with missing values and outliers, the categorical values were numericalized.
<img src="https://user-images.githubusercontent.com/44489165/119504733-374e5280-bda7-11eb-8c1a-82c58cfd02c5.png" width="90%">

The values converted to numbers are normalized to values between 0 and 1 through min-max normalization.
<img src="https://user-images.githubusercontent.com/44489165/119504739-39b0ac80-bda7-11eb-9a88-2cdccbae9cd5.png" width="90%">

# Algorithm
It is applied to the KNN classification algorithm using data that has completed preprocessing.
The accuracy was compared by increasing the value of K.
When K was 1, the accuracy came out the highest, which is unusual
So we should pay attention to why this result came out.
<img src="https://user-images.githubusercontent.com/44489165/119504753-3ddcca00-bda7-11eb-8bb1-e0b4ec5c3945.png" width="90%">

We made a prediction by setting k to 1.
The score was 68, which was not high.
<img src="https://user-images.githubusercontent.com/44489165/119504763-3fa68d80-bda7-11eb-8d61-de06565e3aea.png" width="90%">

# Evaluation
It conducted verification using K-fold Cross-validation.
The progress of increasing k to 5 resulted in an average accuracy of 66.
<img src="https://user-images.githubusercontent.com/44489165/119504787-46350500-bda7-11eb-85f8-2a4f6fa8955c.png" width="90%">
<img src="https://user-images.githubusercontent.com/44489165/119504798-492ff580-bda7-11eb-8f01-9e55c4721822.png" width="90%">

We proceed with an ensemble using bagging to achieve higher accuracy.
The result was an increase of 6 from the average accuracy of 66 to 72.
<img src="https://user-images.githubusercontent.com/44489165/119504807-4b924f80-bda7-11eb-8742-039d077e1193.png" width="90%">

# GUI
I was created GUI to make it easier for users.
Entering data such as prices, years, and manufacturers provided on the Internet predicts the status of used cars.
<img src="https://user-images.githubusercontent.com/44489165/119504815-4df4a980-bda7-11eb-91ae-3b887dd1a315.png" width="90%">
