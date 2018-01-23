# Data Wrangling Steps for Groceries product sale forecasting.

1. Import all the relevant python modules required to read the data from the .CSV file.
         **`import pandas as pd`**
2. Extract the Data from the .CSV file put it as data Frame. Check the sample data. 
       **`orders_df = pd.read_csv('orders.csv')
          orders_df.head()`**
**`department_df = pd.read_csv('departments.csv')
    department_df.head()`**
**`department_df = pd.read_csv('products.csv')
    department_df.head()`**
3. Clean up data as much as possible. Remove any leading or trailing spaces. Drop any Null values where the data should always be present. **`department_df['department'] = department_df['department'].str.strip()`**

  **`department_df.dropna(axis=0,how='any',subset=['department']).head()`**

**`department_df['department'] = department_df['department'].str.strip()`**

**`department_df.dropna(axis=0,how='any',subset=['department']).head()`**

**`product_df['product_name'] = product_df['product_name'].str.strip()`**

**`product_df.dropna(axis=0,how='any',subset=['product_name']).head()`**

4. Understand the data. Check how many total rows are there, how many trained, test and prior orders are there.
**`orders_df['eval_set'].value_counts()`**

**`count_users = orders_df.groupby('user_id').count()['order_id']
count_users.sort_values(ascending = False).head(100)`**

