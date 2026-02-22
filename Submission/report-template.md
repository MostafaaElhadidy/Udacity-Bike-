# Report: Predict Bike Sharing Demand with AutoGluon Solution
#### NAME HERE

## Initial Training
### What did you realize when you tried to submit your predictions? What changes were needed to the output of the predictor to submit your results?
# i realized that kaggle didn't accept my submissions, i had to set any negatives in the data to 0 ex : new_predictions_hpo = new_predictions_hpo.clip(lower=0)

### What was the top ranked model that performed?
# WeightedEnsemble_L3

## Exploratory data analysis and feature creation
### What did the exploratory analysis find and how did you add additional features?
# it found that adding additional features will help the model perform better which it significantly did, i added additional feature by parsing the datetime column to extract the hours from it like so : train['hour'] = pd.to_datetime(train.loc[:,'datetime']).dt.hour


### How much better did your model preform after adding additional features and why do you think that is?
# the model went from RMSE = 1.84 to 0.66 which is great! , because now the model has more features to learn from and it is able to generalize better and not overfit

## Hyper parameter tuning
### How much better did your model preform after trying different hyper parameters?
# my model went from 0.66 to 0.5 which is absolutely geat

### If you were given more time with this dataset, where do you think you would spend more time?
# i think i would spend more time in hypertuning my model more to get more better results

### Create a table with the models you ran, the hyperparameters modified, and the kaggle score.
# (it is also found in the code)


|   model   |     hpo1      |       hpo2        |      hpo3       |   score   |
|-----------|---------------|-------------------|-----------------|-----------|
|  initial  |   'default'   |     'default'     |    'default'    |  1.84592  |
|add_features|   'default'   |     'default'     |    'default'    |  0.66884  |
|    hpo    | 'changed LR'  | 'Changed Estimators' | 'Changed max depth' |  0.50931  |

(table link : https://flic.kr/p/2pPt7GR)

### Create a line plot showing the top model score for the three (or more) training runs during the project.

# Just ctrl + click on the link (they are also found in the code)

![model_train_score.png](https://flic.kr/p/2pPzVNL)

### Create a line plot showing the top kaggle score for the three (or more) prediction submissions during the project.

# Just ctrl + click on the link (they are also found in the code)

![model_test_score.png](https://flic.kr/p/2pPzVNW)

## Summary
# feature engineering and hyperparameter tuning plays a crucial role in the model performance which was very obvious in this project because the results don't lie !