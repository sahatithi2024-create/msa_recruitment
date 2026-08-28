import pandas as pd

# Step 1: Load the messy dataset
df = pd.read_csv("messy_dataset.csv")

# Step 2: Remove completely empty rows
df = df.dropna(how="all")

# Step 3: Remove duplicate applicant IDs
# Keep the first record if the same applicant_id appears more than once
df = df.drop_duplicates(subset="applicant_id", keep="first")

# Step 4: Clean text columns
# Remove extra spaces and make the values consistent

df["name"] = df["name"].str.strip()

# Make domain names consistent
df["domain"] = df["domain"].str.strip().str.title()

# Make subdomain names consistent
df["subdomain"] = df["subdomain"].str.strip().str.title()

# Make signup source names consistent
df["signup_source"] = df["signup_source"].str.strip().str.title()

# Step 5: Clean prior_experience values
# Convert Yes/No and Y/N into the same format

df["prior_experience"] = df["prior_experience"].str.strip().str.lower()

df["prior_experience"] = df["prior_experience"].replace({
    "y": "Yes",
    "yes": "Yes",
    "n": "No",
    "no": "No",
    "unknown": "Unknown"
})

# Fill missing prior experience values
df["prior_experience"] = df["prior_experience"].fillna("Unknown")

# Step 6: Clean completed_task values
df["completed_task"] = df["completed_task"].str.strip().str.title()

# Step 7: Clean year values
# Convert different ways of writing the year into 1 or 2

df["year"] = df["year"].astype(str).str.strip().str.lower()

df["year"] = df["year"].replace({
    "first": "1",
    "1st year": "1",
    "1": "1",
    "second": "2",
    "2nd year": "2",
    "2": "2",
    "nan": "Unknown"
})

# Step 8: Convert numeric columns to numbers
numeric_columns = [
    "prep_hours_last_week",
    "quiz_score",
    "days_since_signup"
]

for column in numeric_columns:
    df[column] = pd.to_numeric(df[column], errors="coerce")

# Step 9: Fix invalid preparation hours
# Preparation hours cannot be negative

df.loc[df["prep_hours_last_week"] < 0, "prep_hours_last_week"] = pd.NA

# Step 10: Fix unrealistic preparation hours
# Replace extremely high values with missing values
# Normal preparation hours are expected to be between 0 and 40

df.loc[df["prep_hours_last_week"] > 40, "prep_hours_last_week"] = pd.NA

# Step 11: Fix quiz scores
# Quiz scores should be between 0 and 100

df.loc[df["quiz_score"] < 0, "quiz_score"] = pd.NA
df.loc[df["quiz_score"] > 100, "quiz_score"] = pd.NA

# Step 12: Fix days_since_signup
# This value cannot be negative

df.loc[df["days_since_signup"] < 0, "days_since_signup"] = pd.NA

# Step 13: Clean missing values
# Fill missing text values with "Unknown"

text_columns = [
    "domain",
    "subdomain",
    "signup_source",
    "year"
]

for column in text_columns:
    df[column] = df[column].fillna("Unknown")

# Fill missing numeric values with the median value
# Median is useful because it is less affected by extreme values

for column in numeric_columns:
    df[column] = df[column].fillna(df[column].median())

# Step 14: Make sure applicant_id is an integer
df["applicant_id"] = pd.to_numeric(
    df["applicant_id"],
    errors="coerce"
)

# Step 15: Sort the dataset by applicant_id
df = df.sort_values("applicant_id")

# Step 16: Save the cleaned dataset
df.to_csv("clean_dataset.csv", index=False)

# Step 17: Display a success message
print("Dataset cleaned successfully!")
print("Clean dataset saved as clean_dataset.csv")

# Display the first 5 rows
print("\nFirst 5 rows of the cleaned dataset:")
print(df.head())

print("Dataset cleaning completed successfully!")

