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



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Random Forest</th>
      <th>XGBoost</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Test MAE ($)</th>
      <td>13.941891</td>
      <td>16.125940</td>
    </tr>
    <tr>
      <th>Train MAE ($)</th>
      <td>8.605707</td>
      <td>14.644382</td>
    </tr>
    <tr>
      <th>Test RMSE ($)</th>
      <td>26.992080</td>
      <td>29.627258</td>
    </tr>
    <tr>
      <th>Train RMSE ($)</th>
      <td>18.604751</td>
      <td>26.036951</td>
    </tr>
    <tr>
      <th>Test R2</th>
      <td>0.654387</td>
      <td>0.583610</td>
    </tr>
    <tr>
      <th>Train R2</th>
      <td>0.847793</td>
      <td>0.701897</td>
    </tr>
  </tbody>
</table>
</div>



### ***Future Steps***
- Consider expanding the EDA sections
- Predict the log price
- Try different models

---

## Sephora Product Price Analysis Dashboard

Created a Power BI Dashboard analyzing the prices, categories, and other details of Sephora's products.




