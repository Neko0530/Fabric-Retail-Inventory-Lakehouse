# Retail Store Inventory Lakehouse (Microsoft Fabric)

A starter Microsoft Fabric project on the Kaggle **Retail Store Inventory** dataset.

`load_retail_inventory.ipynb` reads `retail_store_inventory.csv` from the lakehouse Files folder (`Files/kaggle_data/`), cleans the column names (spaces and symbols become underscores) and saves the data as the Delta table `retail_store_inventory`, ready for SQL and Power BI.

I ran the same notebook in two lakehouses (`sales_lakehouse` and `retail`), so only one copy is kept here.

## Run it yourself
1. Download the Retail Store Inventory CSV from Kaggle.
2. Create a lakehouse and upload the file to `Files/kaggle_data/`.
3. Import the notebook, attach the lakehouse and run it.

## Tools
Microsoft Fabric (Lakehouse, notebooks), pandas, PySpark, Delta tables.
