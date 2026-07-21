# 🐼 Data Cleaning & Analysis Challenge (`employees_raw.xlsx`)

This project focuses on applying core data manipulation and wrangling concepts on a sample employee dataset using Python and `pandas`.

---

## 📋 Challenge Roadmap

### Phase 1: Exploration & Inspection
- [ ] **Q1:** Load dataset and determine row/column dimensions.
- [ ] **Q2:** Inspect the top 5 and bottom 5 records.
- [ ] **Q3:** Audit column data types and missing value counts.
- [ ] **Q4:** Calculate summary statistics for numerical features.

### Phase 2: Accessing & Selection
- [ ] **Q5:** Isolate the `Salary` column as a single-column object.
- [ ] **Q6:** Subset the DataFrame to display only `Name` and `Age`.
- [ ] **Q7:** Retrieve the first record by positional index.
- [ ] **Q8:** Filter for records where `Age > 30`.
- [ ] **Q9:** Filter for records where `Country == 'UK'` AND `Age > 25`.
- [ ] **Q10:** Select employees whose name starts with 'A'.
- [ ] **Q11:** Select employees located in 'USA' or 'UK'.
- [ ] **Q12:** Exclude employees located in 'Canada'.

### Phase 3: Data Cleaning & Transformation
- [ ] **Q13:** Calculate missing value counts per column.
- [ ] **Q14:** Impute missing `Age` entries with `0`.
- [ ] **Q15:** Drop all remaining rows containing null values.
- [ ] **Q16:** Rename `Age` column to `Years`.
- [ ] **Q17:** Cast `Years` column to decimal (float) type.

### Phase 4: Data Updates & Modifications
- [ ] **Q18:** Update specific cell entries for Bob Jones.
- [ ] **Q19:** Convert all country text strings to uppercase.
- [ ] **Q20:** Append a new record to the end of the table.
- [ ] **Q21:** Remove row at index position 2.
- [ ] **Q22:** Drop the `Join_Date` column.

### Phase 5: Summarizing & Exporting
- [ ] **Q23:** Compute value counts for the `Country` column.
- [ ] **Q24:** Calculate average salary grouped by `Department`.
- [ ] **Q25:** Sort dataset by salary descending.
- [ ] **Q26:** Export final dataset to `cleaned_employees.xlsx` without row numbers.
