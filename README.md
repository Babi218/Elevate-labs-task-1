# Elevate-labs-task-1
README — E-Commerce Interaction Data Cleaning

Project: Task 1 – Data Cleaning and Preprocessing
Tool: Python (Pandas)
Input: E-commerece_sales_data_2024.csv (a user interaction log — user_id, product_id, interaction type, timestamp)
What I did

    Removed 295 fully blank rows left over from the raw export
    Dropped an empty extra column (Unnamed: 4) that had no data
    Standardized column headers to lowercase with underscores: user_id, product_id, interaction_type, timestamp
    Filled 128 missing interaction_type values with "unknown" instead of deleting those rows, since the rest of the data in them was valid
    Cleaned up text formatting (trimmed spaces, lowercased interaction types: purchase/view/like/unknown)
    Converted timestamp from dd/mm/yyyy H:M text into a proper datetime, then reformatted consistently as dd-mm-yyyy HH:MM
    Fixed data types: user_id as integer, product_id and interaction_type as clean strings
    Checked for and removed duplicate rows (found 0 true duplicates once blank rows were excluded)
    Sorted by user_id and reset the index

Result

    Raw rows: 3,294 → Cleaned rows: 2,999
    Final columns: user_id, product_id, interaction_type, timestamp
    No nulls, no duplicates, consistent formatting throughout

Note

This dataset didn't include fields like gender, country, age, or price, so those specific cleaning steps weren't applicable — the equivalent checks (missing values, duplicates, date formatting, dtypes, text standardization) were all done on the columns that do exist.
