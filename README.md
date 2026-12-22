# **An Overview of Sephora Product Prices**
#### *Created by: Donique South*
An analysis of the prices, categories, and other details of Sephora's products.

## Sephora Product Price Prediction Model

*Can the price of a cosmetic product be predicted given features such as the brand, category, and ingredients?* 

### **Dataset**
This Dataset was retrieved from Kaggle
(Source: https://www.kaggle.com/datasets/raghadalharbi/all-products-available-on-sephora-website/data)

The dataset has 9168 rows and 21 columns.

### **Libaries Used**
- Pandas
- Scikit Learn
- Matplotlib
- Seaborn
- XGBoost




### ***Data Overview***

***Target:*** Price

***Features:***
- id
- brand                    
- category                
- name                      
- size                      
- rating                    
- number_of_reviews         
- love                       
- price                     
- value_price               
- URL                       
- MarketingFlags            
- MarketingFlags_content    
- options                   
- details                   
- how_to_use                
- ingredients               
- online_only               
- exclusive                 
- limited_edition           
- limited_time_offer     

This dataset has zero null values and zero duplicate values.


### ***Data Cleaning***


These features were dropped due to irrelevance, high cardinality, or possible data leakage:
- id
- name 
- love
- value_price
- rating 
- number_of_reviews 
- URL
- MarketingFlags
- MarketingFlags_content 
- options       
- details   
- how_to_use     



### ***Exploratory Data Analysis***

The target ('price') has a right skewed distribution, which was taken into consideration throughout creating this project.
![alt text](image.png)
![alt text](image-1.png)

There were not any significant correlations between the numerical features and target.
![alt text](image-2.png)



### ***Data Preprocessing Methodology***

- Train/Test Split: 70% Train, 30% Test
- Data Encoding:
    - Target Encoding for features "brand", "category", and "size"
    - Tfidf Vectorizer for "ingredients" feature
- Data was encoded and scaled in a pipeline


### ***Models Used***
Linear Regression, K Nearest Neighbours, Random Forest, Ridge Regression, Support Vector Machine, XGBoost



### ***Results***
- The Top 2 Best Models Untuned: **Random Forest** and **XGBoost**

- Both models were tuned using GridSearch

- The untuned and tuned models were compared using metrics MAE, RMSE, and R2

- **Random Forest** appeared to have the best results

- There is a slight suspicion of overfitting in the Random Forest model when looking at the MAE and RMSE due to the significant difference between the test and train results.



| Metric | Random Forest | XGBoost |
|---|---|---|
| Test MAE ($) | **13.94** | 16.13 |
| Train MAE ($) | 8.61 | 14.64 |
| Test RMSE ($) | **26.99** | 29.63 |
| Train RMSE ($) | 18.60 | 26.04 |
| Test R² | **0.65** | 0.58 |
| Train R² | 0.85 | 0.70 |




### ***Future Steps***
- Consider expanding the EDA sections
- Predict the log price
- Try different models
- Try SHAP feature analysis

---

## Sephora Product Price Analysis Dashboard

Created a Power BI Dashboard analyzing the prices, categories, and other details of Sephora's products.




