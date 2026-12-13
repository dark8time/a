# Data Science and Analytics (502)

Run programs in order within each practical. Some programs depend on earlier cells and supplied datasets.

## Practical No. 1(a) - Data Science Introduction & Basics

### Program 1 - Python Code

```python
# Exploring existing Python packages

import numpy as np
import pandas as pd
import matplotlib
import seaborn as sns
import scipy
import sklearn

print("===== PYTHON DATA SCIENCE PACKAGES =====")

print("NumPy Version:", np.__version__)
print("Pandas Version:", pd.__version__)
print("Matplotlib Version:", matplotlib.__version__)
print("Seaborn Version:", sns.__version__)
print("SciPy Version:", scipy.__version__)
print("Scikit-learn Version:", sklearn.__version__)

print("\nAll packages imported successfully.")
```

### Program 2 - Python Code

```python
# Exploring an Application Programming Interface (API)

import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

try:
    response = requests.get(url, timeout=15)

    print("===== API EXPLORATION =====")
    print("API URL:", url)
    print("Status Code:", response.status_code)

    if response.status_code == 200:
        data = response.json()

        print("\nAPI Response:")
        print("User ID:", data["userId"])
        print("Post ID:", data["id"])
        print("Title:", data["title"])
        print("Body:", data["body"])

    else:
        print("API request was unsuccessful.")

except requests.exceptions.RequestException as error:
    print("API connection error:", error)
```

### Program 3 - Python Code

```python
# Exploring built-in datasets using Scikit-learn

from sklearn.datasets import (
    load_iris,
    load_wine,
    load_breast_cancer,
    load_diabetes
)

datasets = {
    "Iris": load_iris(),
    "Wine": load_wine(),
    "Breast Cancer": load_breast_cancer(),
    "Diabetes": load_diabetes()
}

print("===== EXPLORING EXISTING DATASETS =====\n")

for name, dataset in datasets.items():
    print("Dataset:", name)
    print("Number of Records:", dataset.data.shape[0])
    print("Number of Features:", dataset.data.shape[1])

    if hasattr(dataset, "target_names"):
        print("Target Classes:", dataset.target_names)

    print("-" * 45)
```

### Program 4 - Python Code

```python
# Exploring existing Machine Learning models

from sklearn.linear_model import LinearRegression, LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.cluster import KMeans

models = {
    "Linear Regression": LinearRegression(),
    "Logistic Regression": LogisticRegression(max_iter=1000),
    "Decision Tree": DecisionTreeClassifier(max_depth=3),
    "Random Forest": RandomForestClassifier(
        n_estimators=100, random_state=42
    ),
    "K-Means Clustering": KMeans(
        n_clusters=3, random_state=42, n_init=10
    )
}

print("===== EXPLORING MACHINE LEARNING MODELS =====\n")

for name, model in models.items():
    print("Model:", name)
    print("Algorithm:", type(model).__name__)
    print("Configuration:", model.get_params())
    print("-" * 55)
```

### Program 5 - R Code

```r
cat("===== R PROGRAMMING EXPLORATION =====\n\n")

cat("R Version:", R.version.string, "\n\n")

# Variables
name <- "Data Science"
students <- 30
percentage <- 85.5

cat("Subject:", name, "\n")
cat("Number of Students:", students, "\n")
cat("Percentage:", percentage, "\n\n")

# Vector
marks <- c(75, 80, 85, 90, 95)

cat("Student Marks:\n")
print(marks)

# Statistical operations
cat("\nMean:", mean(marks), "\n")
cat("Maximum:", max(marks), "\n")
cat("Minimum:", min(marks), "\n")
cat("Standard Deviation:", sd(marks), "\n")

# Data Frame
student_data <- data.frame(
    Name = c("Alice", "Bob", "Charlie"),
    Marks = c(85, 90, 88)
)

cat("\nStudent Data Frame:\n")
print(student_data)

cat("\nR programming executed successfully.\n")
```

## Practical No. 1(b) - Data Science Methodology

### Program 1 - Python Code

```python
import pandas as pd

methodology = {
    "Stage": [
        "Business Understanding",
        "Analytic Approach",
        "Data Requirements",
        "Data Collection",
        "Data Understanding",
        "Data Preparation",
        "Modelling",
        "Evaluation",
        "Deployment",
        "Feedback"
    ],
    "Application": [
        "Define the phishing detection problem",
        "Select supervised classification",
        "Identify email and security features",
        "Collect labelled email information",
        "Examine patterns and data quality",
        "Clean data and engineer features",
        "Plan Decision Tree classification",
        "Assess classification performance",
        "Integrate with email security",
        "Review and improve detection"
    ]
}

df = pd.DataFrame(methodology)

print("DATA SCIENCE METHODOLOGY")
print("Case Study: Phishing Email Detection\n")
display(df)

print("\nTotal Methodology Stages:", len(df))
print("Methodology summary generated successfully.")
```

## Practical No. 2(a) - NumPy

### Program 1 - Python Code

```python
import numpy as np

one_d = np.array([10, 20, 30, 40])
two_d = np.array([[1, 2, 3], [4, 5, 6]])
three_d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
nd_array = np.arange(24).reshape(2, 3, 4)

for label, arr in [("1D", one_d), ("2D", two_d), ("3D", three_d), ("ND", nd_array)]:
    print(f"{label}: shape={arr.shape}, dimensions={arr.ndim}, elements={arr.size}")
print("2D array:\n", two_d)
print("3D array shape:", three_d.shape)
print("ND array shape:", nd_array.shape)
```

### Program 2 - Python Code

```python
a = np.array([[1, 2, 3], [4, 5, 6]])
row = np.array([10, 20, 30])
print("Broadcasting result:\n", a + row)
print("Element at row 1, column 2:", a[1, 2])
print("First row:", a[0, :])
print("First two columns:\n", a[:, :2])
print("Every second element:", np.array([0, 1, 2, 3, 4, 5])[::2])
```

### Program 3 - Python Code

```python
x = np.array([1, 2, 3])
y = np.array([4, 5, 6])
print("Concatenate:", np.concatenate((x, y)))
print("Stack:\n", np.stack((x, y)))
print("Vertical stack:\n", np.vstack((x, y)))
print("Horizontal stack:", np.hstack((x, y)))
print("Split:", np.array_split(np.arange(8), 2))
print("Insert:", np.insert(x, 1, 99))
print("Append:", np.append(x, 4))
print("Delete:", np.delete(x, 1))

words = np.array(["data science", "cyber security", "python"])
print("Upper:", np.char.upper(words))
print("Title:", np.char.title(words))
print("Capitalize:", np.char.capitalize(words))
print("Add:", np.add(x, y))
print("Subtract:", np.subtract(y, x))
print("Multiply:", np.multiply(x, y))
print("Divide:", np.divide(y, x))
print("Power:", np.power(x, 2))

values = np.array([10, 20, 30, 40, 50])
print("Mean:", np.mean(values), "Median:", np.median(values))
print("Min:", np.min(values), "Max:", np.max(values))
print("Std:", round(np.std(values), 3), "Variance:", np.var(values))
print("Sum:", np.sum(values), "Square root:", np.sqrt(values))
```

### Program 4 - Python Code

```python
print("arange:", np.arange(0, 10, 2))
print("linspace:", np.linspace(0, 1, 5))
np.random.seed(42)
print("Random integers:", np.random.randint(1, 100, size=5))

matrix = np.arange(1, 13).reshape(3, 4)
print("Reshaped 3x4 array:\n", matrix)
view = matrix.ravel()
print("Ravel:", view)
print("Flatten copy:", matrix.flatten())
```

## Practical No. 2(b) - Pandas

### Program 1 - Python Code

```python
import pandas as pd

marks = pd.Series([78, 85, 91, 67, 88], index=["Asha", "Bilal", "Chen", "Divya", "Ethan"], name="Marks")
print("Series:\n", marks)
print("empty:", marks.empty)
print("ndim:", marks.ndim)
print("size:", marks.size)
print("dtype:", marks.dtype)
print("values:", marks.values)
print("head:\n", marks.head(3))
print("tail:\n", marks.tail(2))
```

### Program 2 - Python Code

```python
students = pd.DataFrame({
    "Name": ["Asha", "Bilal", "Chen", "Divya", "Ethan"],
    "Marks": [78, 85, 91, 67, 88],
    "Department": ["CS", "CS", "IT", "CS", "IT"]
})
print("DataFrame:\n", students)
print("dtypes:\n", students.dtypes)
print("T (transpose):\n", students.T)
print("empty:", students.empty)
print("ndim:", students.ndim)
print("shape:", students.shape)
print("size:", students.size)
print("values:\n", students.values)
print("head:\n", students.head(3))
print("tail:\n", students.tail(2))
print("info:")
students.info()
```

### Program 3 - Python Code

```python
records = pd.DataFrame({
    "Date": ["2026-01-05", "2026-02-10", "2026-03-15", "2026-04-20"],
    "Alerts": [12, 18, 9, 21]
})
records["Date"] = pd.to_datetime(records["Date"])
records["Month"] = records["Date"].dt.month_name()
records["Year"] = records["Date"].dt.year
print(records)
print("Date column type:", records["Date"].dtype)
print("Records from March onward:\n", records[records["Date"] >= "2026-03-01"])
```

## Practical No. 2(c) - Matplotlib and Seaborn

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv(find_dataset("automobile.csv"))
print("Dataset shape:", df.shape)
print(df[["make", "body-style", "price", "engine-size", "horsepower"]].head())
```

### Program 2 - Python Code

```python
months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
alerts = [12, 17, 14, 22, 19, 27]
resolved = [10, 15, 13, 19, 18, 24]

fig, axes = plt.subplots(1, 2, figsize=(12, 4))
axes[0].plot(months, alerts, marker="o", linestyle="--", label="Reported")
axes[0].plot(months, resolved, marker="s", linestyle="-", label="Resolved")
axes[0].set_title("Monthly Security Alerts")
axes[0].set_xlabel("Month")
axes[0].set_ylabel("Number of Alerts")
axes[0].grid(True)
axes[0].legend()

axes[1].scatter(df["engine-size"], df["price"], alpha=0.6)
axes[1].set_title("Engine Size vs Price")
axes[1].set_xlabel("Engine Size")
axes[1].set_ylabel("Price")
axes[1].grid(True)
plt.tight_layout()
plt.show()
```

### Program 3 - Python Code

```python
top_makes = df.groupby("make")["price"].mean().sort_values(ascending=False).head(7)
fig, axes = plt.subplots(1, 3, figsize=(15, 4))
axes[0].bar(top_makes.index, top_makes.values)
axes[0].set_title("Average Price by Make")
axes[0].set_xlabel("Make")
axes[0].set_ylabel("Average Price")
axes[0].tick_params(axis="x", rotation=45)

axes[1].hist(df["price"].dropna(), bins=15, edgecolor="black")
axes[1].set_title("Price Distribution")
axes[1].set_xlabel("Price")
axes[1].set_ylabel("Frequency")

body_counts = df["body-style"].value_counts()
axes[2].pie(body_counts.values, labels=body_counts.index, autopct="%1.1f%%")
axes[2].set_title("Vehicle Body Style")
plt.tight_layout()
plt.show()
```

### Program 4 - Python Code

```python
plt.figure(figsize=(8, 4))
sns.countplot(data=df, x="body-style", order=df["body-style"].value_counts().index, color="steelblue")
plt.title("Number of Vehicles by Body Style")
plt.xlabel("Body Style")
plt.ylabel("Count")
plt.xticks(rotation=20)
plt.tight_layout()
plt.show()
```

## Practical No. 2(d) - SciPy and Scikit-learn

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import numpy as np
from scipy import stats
from sklearn.datasets import load_iris
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, MinMaxScaler, OneHotEncoder, LabelEncoder

iris = load_iris(as_frame=True)
iris_df = iris.frame
print("Iris dataset shape:", iris_df.shape)
print(iris_df.head())
print("SciPy z-score for sample values:", np.round(stats.zscore([10, 12, 13, 15, 20]), 2))
```

### Program 2 - Python Code

```python
sample = pd.DataFrame({"Age": [20, 25, 30, 35, 40], "Income": [20000, 35000, 50000, 65000, 80000]})
standardized = StandardScaler().fit_transform(sample)
normalized = MinMaxScaler().fit_transform(sample)
print("Original data:\n", sample)
print("Standardized:\n", pd.DataFrame(standardized, columns=sample.columns).round(2))
print("Normalized:\n", pd.DataFrame(normalized, columns=sample.columns).round(2))
```

### Program 3 - Python Code

```python
incomplete = pd.DataFrame({"Age": [22, np.nan, 31, 27], "Score": [80, 75, np.nan, 90]})
imputer = SimpleImputer(strategy="median")
imputed = pd.DataFrame(imputer.fit_transform(incomplete), columns=incomplete.columns)
print("Before imputation:\n", incomplete)
print("After median imputation:\n", imputed)
print("Remaining missing values:", int(imputed.isna().sum().sum()))
```

### Program 4 - Python Code

```python
categories = pd.DataFrame({"Department": ["Cyber Security", "Data Science", "Cyber Security", "Networking"]})
label_encoder = LabelEncoder()
encoded_labels = label_encoder.fit_transform(categories["Department"])
one_hot = pd.get_dummies(categories, columns=["Department"], dtype=int)
print("Original categories:\n", categories)
print("Label encoded:", encoded_labels)
print("One-hot encoded:\n", one_hot)
```

## Practical No. 3(a) - Data Analysis

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import numpy as np

df = pd.read_csv(find_dataset("automobile.csv"))
print("Dataset loaded successfully")
print("Shape:", df.shape)
print("Data types:\n", df.dtypes.head(12))
print("First five rows:\n", df.head())
```

### Program 2 - Python Code

```python
reduced = df.drop(columns=["symboling", "normalized-losses"], errors="ignore")
print("Columns after drop:", len(reduced.columns))

make_lookup = pd.DataFrame({"make": sorted(df["make"].dropna().unique()), "origin_group": ["Group A" if i % 2 == 0 else "Group B" for i in
range(df["make"].nunique())]})
merged = df.merge(make_lookup, on="make", how="left")
sorted_data = merged.sort_values("price", ascending=False)
print("Merged shape:", merged.shape)
print("Top five highest-priced records:\n", sorted_data[["make", "body-style", "price", "origin_group"]].head())

part_a = df.head(5)
part_b = df.tail(5)
combined = pd.concat([part_a, part_b], ignore_index=True)
print("Concatenated rows:", combined.shape[0])
```

### Program 3 - Python Code

```python
numeric = df.select_dtypes(include="number")
print("Statistical summary:\n", numeric.describe().round(2))
print("Skewness:\n", numeric.skew(numeric_only=True).round(2))
correlation = numeric.corr(numeric_only=True)
print("Correlation with price:\n", correlation["price"].sort_values(ascending=False).head(8))

column = "price"
q1, q3 = df[column].quantile([0.25, 0.75])
iqr = q3 - q1
lower, upper = q1 - 1.5 * iqr, q3 + 1.5 * iqr
outliers = df[(df[column] < lower) | (df[column] > upper)]
print(f"IQR bounds for {column}: {lower:.2f} to {upper:.2f}")
print("Detected price outliers:", len(outliers))
```

### Program 4 - Python Code

```python
import matplotlib.pyplot as plt
import seaborn as sns
plt.figure(figsize=(10, 7))
sns.heatmap(correlation, cmap="coolwarm", center=0, annot=False)
plt.title("Correlation Matrix – Automobile Dataset")
plt.tight_layout()
plt.show()
```

## Practical No. 3(b) - Data Wrangling

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import numpy as np
from sklearn.preprocessing import StandardScaler, MinMaxScaler

df = pd.read_csv(find_dataset("car_data.csv"))
print("Original shape:", df.shape)
print("Missing values (top columns):\n", df.isna().sum().sort_values(ascending=False).head(8))
print(df.head(3))
```

### Program 2 - Python Code

```python
work = df.copy()
missing_before = int(work.isna().sum().sum())
for col in work.select_dtypes(include="number").columns:
    work[col] = work[col].fillna(work[col].median())
for col in work.select_dtypes(include="object").columns:
    mode = work[col].mode(dropna=True)
    if not mode.empty:
        work[col] = work[col].fillna(mode.iloc[0])
print("Missing values before:", missing_before)
print("Missing values after:", int(work.isna().sum().sum()))

work["Year"] = pd.to_numeric(work["Year"], errors="coerce").fillna(work["Year"].median()).astype(int)
work["Vehicle Age"] = 2026 - work["Year"]
print("Year dtype:", work["Year"].dtype)
print(work[["Make", "Model", "Year", "Vehicle Age", "Price"]].head())
```

### Program 3 - Python Code

```python
numeric_columns = [c for c in ["Price", "Kilometer", "Year"] if c in work.columns]
standardized = StandardScaler().fit_transform(work[numeric_columns])
normalized = MinMaxScaler().fit_transform(work[numeric_columns])
print("Standardized sample:\n", pd.DataFrame(standardized, columns=numeric_columns).head().round(2))
print("Normalized sample:\n", pd.DataFrame(normalized, columns=numeric_columns).head().round(2))
```

### Program 4 - Python Code

```python
work["Price Band"] = pd.cut(work["Price"], bins=3, labels=["Budget", "Mid-range", "Premium"])
print("Price bands:\n", work["Price Band"].value_counts().sort_index())
encoded = pd.get_dummies(work[["Fuel Type", "Transmission"]], dtype=int)
print("Encoded categorical columns:", encoded.columns.tolist())
print(encoded.head())
```

## Practical No. 4(a) - Exploratory Data Analysis

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv(find_dataset("automobile.csv"))
print("Shape:", df.shape)
print("Missing values:\n", df.isna().sum().sort_values(ascending=False).head())
print("Descriptive statistics:\n", df[["price", "engine-size", "horsepower", "city-mpg", "highway-mpg"]].describe().round(2))
print("Body-style counts:\n", df["body-style"].value_counts())
```

### Program 2 - Python Code

```python
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
sns.histplot(df["price"].dropna(), kde=True, color="steelblue", ax=axes[0])
axes[0].set_title("Distribution of Vehicle Price")
axes[0].set_xlabel("Price")
sns.countplot(data=df, x="body-style", order=df["body-style"].value_counts().index, color="steelblue", ax=axes[1])
axes[1].set_title("Vehicle Body Style Counts")
axes[1].tick_params(axis="x", rotation=25)
plt.tight_layout()
plt.show()
```

### Program 3 - Python Code

```python
clean = df.dropna(subset=["engine-size", "price", "city-mpg", "horsepower"])
engine_price_corr = clean["engine-size"].corr(clean["price"])
mpg_price_corr = clean["city-mpg"].corr(clean["price"])
print("Correlation: engine-size vs price:", round(engine_price_corr, 3))
print("Correlation: city-mpg vs price:", round(mpg_price_corr, 3))

fig, axes = plt.subplots(1, 2, figsize=(12, 4))
sns.regplot(data=clean, x="engine-size", y="price", color="steelblue", ax=axes[0], scatter_kws={"alpha":0.6})
axes[0].set_title("Engine Size vs Price")
sns.regplot(data=clean, x="city-mpg", y="price", lowess=True, color="steelblue", ax=axes[1], scatter_kws={"alpha":0.6})
axes[1].set_title("City MPG vs Price")
plt.tight_layout()
plt.show()
```

### Program 4 - Python Code

```python
plt.figure(figsize=(9, 4))
sns.boxplot(data=clean, x="body-style", y="price", color="steelblue")
plt.title("Vehicle Price by Body Style")
plt.xlabel("Body Style")
plt.ylabel("Price")
plt.xticks(rotation=20)
plt.tight_layout()
plt.show()

selected = clean[["price", "engine-size", "horsepower", "city-mpg", "highway-mpg"]]
print("Multivariate correlation matrix:\n", selected.corr().round(2))
```

## Practical No. 5(a) - Model Selection and Evaluation

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.tree import DecisionTreeRegressor
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

df = pd.read_csv(find_dataset("automobile.csv"))
features = ["engine-size", "horsepower", "curb-weight", "highway-mpg"]
model_data = df[features + ["price"]].dropna()
X = model_data[features]
y = model_data["price"]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)
print("Training records:", len(X_train), "Testing records:", len(X_test))
```

### Program 2 - Python Code

```python
models = {
    "Linear Regression": LinearRegression(),
    "Decision Tree": DecisionTreeRegressor(max_depth=4, random_state=42),
    "Random Forest": RandomForestRegressor(n_estimators=150, max_depth=6, random_state=42)
}
rows = []
for name, model in models.items():
    model.fit(X_train, y_train)
    train_pred = model.predict(X_train)
    test_pred = model.predict(X_test)
    rows.append({
        "Model": name,
        "Train MAE": mean_absolute_error(y_train, train_pred),
        "Test MAE": mean_absolute_error(y_test, test_pred),
        "Train RMSE": np.sqrt(mean_squared_error(y_train, train_pred)),
        "Test RMSE": np.sqrt(mean_squared_error(y_test, test_pred)),
        "Train R2": r2_score(y_train, train_pred),
        "Test R2": r2_score(y_test, test_pred)
    })
results = pd.DataFrame(rows).set_index("Model")
print(results.round(3))
```

### Program 3 - Python Code

```python
best_name = results["Test R2"].idxmax()
best_model = models[best_name]
predictions = best_model.predict(X_test)
print("Selected model based on test R2:", best_name)

fig, axes = plt.subplots(1, 2, figsize=(12, 4))
results[["Train R2", "Test R2"]].plot(kind="bar", ax=axes[0])
axes[0].set_title("In-sample and Test R-squared")
axes[0].set_ylabel("R-squared")
axes[0].tick_params(axis="x", rotation=20)

axes[1].scatter(y_test, predictions, alpha=0.7)
low = min(y_test.min(), predictions.min())
high = max(y_test.max(), predictions.max())
axes[1].plot([low, high], [low, high], linestyle="--")
axes[1].set_title(f"Actual vs Predicted – {best_name}")
axes[1].set_xlabel("Actual Price")
axes[1].set_ylabel("Predicted Price")
plt.tight_layout()
plt.show()
```

## Practical No. 5(b) - Prediction and Decision Making

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LinearRegression, Ridge
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

df = pd.read_csv(find_dataset("automobile.csv"))
features = ["engine-size", "horsepower", "curb-weight", "highway-mpg"]
model_data = df[features + ["price"]].dropna()
X, y = model_data[features], model_data["price"]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)
print("Prepared feature columns:", features)
```

### Program 2 - Python Code

```python
baseline = make_pipeline(SimpleImputer(strategy="median"), StandardScaler(), LinearRegression())
baseline.fit(X_train, y_train)
pred = baseline.predict(X_test)
print("MAE:", round(mean_absolute_error(y_test, pred), 2))
print("RMSE:", round(np.sqrt(mean_squared_error(y_test, pred)), 2))
print("R-squared:", round(r2_score(y_test, pred), 3))

example_car = pd.DataFrame([{
    "engine-size": 130,
    "horsepower": 100,
    "curb-weight": 2500,
    "highway-mpg": 30
}])
example_prediction = baseline.predict(example_car)[0]
print("Estimated price for example vehicle:", round(example_prediction, 2))
print("This is a model estimate for the example inputs, not a market quotation.")
```

### Program 3 - Python Code

```python
ridge = make_pipeline(SimpleImputer(strategy="median"), StandardScaler(), Ridge(alpha=1.0))
ridge.fit(X_train, y_train)
ridge_pred = ridge.predict(X_test)
print("Baseline test R2:", round(r2_score(y_test, pred), 3))
print("Ridge test R2:", round(r2_score(y_test, ridge_pred), 3))
cv_scores = cross_val_score(ridge, X, y, cv=5, scoring="r2")
print("Ridge 5-fold CV R2 scores:", np.round(cv_scores, 3))
print("Mean cross-validation R2:", round(cv_scores.mean(), 3))
```

### Program 4 - Python Code

```python
residuals = y_test - ridge_pred
plt.figure(figsize=(7, 4))
plt.scatter(ridge_pred, residuals, alpha=0.7)
plt.axhline(0, linestyle="--")
plt.title("Residuals vs Predicted Price")
plt.xlabel("Predicted Price")
plt.ylabel("Residual")
plt.tight_layout()
plt.show()
print("Mean residual:", round(residuals.mean(), 2))
```

## Practical No. 6 - Regression: Linear and Logistic

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression, LogisticRegression
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score, accuracy_score, confusion_matrix, classification_report

# Linear regression: estimate automobile price
auto = pd.read_csv(find_dataset("automobile.csv"))
features = ["engine-size", "horsepower", "curb-weight"]
linear_data = auto[features + ["price"]].dropna()
X = linear_data[features]
y = linear_data["price"]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)
linear_model = LinearRegression().fit(X_train, y_train)
linear_pred = linear_model.predict(X_test)
print("LINEAR REGRESSION – AUTOMOBILE PRICE")
print("MAE:", round(mean_absolute_error(y_test, linear_pred), 2))
print("RMSE:", round(np.sqrt(mean_squared_error(y_test, linear_pred)), 2))
print("R2:", round(r2_score(y_test, linear_pred), 3))
```

### Program 2 - Python Code

```python
plt.figure(figsize=(6, 4))
plt.scatter(y_test, linear_pred, alpha=0.7)
low, high = min(y_test.min(), linear_pred.min()), max(y_test.max(), linear_pred.max())
plt.plot([low, high], [low, high], linestyle="--")
plt.xlabel("Actual Price")
plt.ylabel("Predicted Price")
plt.title("Linear Regression: Actual vs Predicted")
plt.tight_layout()
plt.show()
```

### Program 3 - Python Code

```python
titanic = pd.read_csv(find_dataset("titanic.csv"))
features = ["Pclass", "Sex", "Age", "SibSp", "Parch", "Fare", "Embarked"]
log_data = titanic[features + ["Survived"]].copy()
log_data["Age"] = log_data["Age"].fillna(log_data["Age"].median())
log_data["Embarked"] = log_data["Embarked"].fillna(log_data["Embarked"].mode()[0])
X = pd.get_dummies(log_data[features], columns=["Sex", "Embarked"], drop_first=True, dtype=int)
y = log_data["Survived"]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42, stratify=y)
log_model = LogisticRegression(max_iter=1000).fit(X_train, y_train)
log_pred = log_model.predict(X_test)
print("LOGISTIC REGRESSION – TITANIC SURVIVAL")
print("Accuracy:", round(accuracy_score(y_test, log_pred), 3))
print("Confusion matrix:\n", confusion_matrix(y_test, log_pred))
print(classification_report(y_test, log_pred, target_names=["Did not survive", "Survived"]))
```

## Practical No. 7 - Classification, Decision Trees and Random Forest

### Program 1 - Python Code

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, plot_tree
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report, ConfusionMatrixDisplay

data = load_breast_cancer(as_frame=True)
X, y = data.data, data.target
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42, stratify=y)
print("Dataset shape:", X.shape)
print("Classes:", list(data.target_names))
print("Training records:", len(X_train), "Testing records:", len(X_test))
```

### Program 2 - Python Code

```python
tree = DecisionTreeClassifier(max_depth=4, random_state=42)
tree.fit(X_train, y_train)
tree_pred = tree.predict(X_test)
print("Decision Tree Accuracy:", round(accuracy_score(y_test, tree_pred), 3))
print("Confusion Matrix:\n", confusion_matrix(y_test, tree_pred))
print(classification_report(y_test, tree_pred, target_names=data.target_names))

plt.figure(figsize=(16, 8))
plot_tree(tree, feature_names=data.feature_names, class_names=data.target_names, filled=True, max_depth=3, fontsize=7)
plt.title("Decision Tree Classifier")
plt.tight_layout()
plt.show()
```

### Program 3 - Python Code

```python
forest = RandomForestClassifier(n_estimators=200, random_state=42)
forest.fit(X_train, y_train)
forest_pred = forest.predict(X_test)
print("Random Forest Accuracy:", round(accuracy_score(y_test, forest_pred), 3))
print("Confusion Matrix:\n", confusion_matrix(y_test, forest_pred))
print(classification_report(y_test, forest_pred, target_names=data.target_names))

comparison = pd.DataFrame({
    "Model": ["Decision Tree", "Random Forest"],
    "Accuracy": [accuracy_score(y_test, tree_pred), accuracy_score(y_test, forest_pred)]
})
print(comparison)
comparison.plot(x="Model", y="Accuracy", kind="bar", legend=False, ylim=(0, 1), title="Classifier Accuracy Comparison")
plt.ylabel("Accuracy")
plt.tight_layout()
plt.show()
```

## Practical No. 8 - Clustering

### Program 1 - Python Code

```python
from pathlib import Path
import pandas as pd

def find_dataset(filename):
    candidates = []
    here = Path.cwd()
    for base in [here, *here.parents]:
        candidates.append(base / "datasets" / filename)
        candidates.append(base / "DSA_Practical_Journal" / "datasets" / filename)
    # Also support running from the extracted journal root.
    candidates.append(Path("datasets") / filename)
    for candidate in candidates:
        if candidate.exists():
            return candidate
    raise FileNotFoundError(
        f"Could not find {filename}. Keep the supplied datasets folder beside the practical folders."
    )

import numpy as np
import matplotlib.pyplot as plt
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
from sklearn.decomposition import PCA

df = pd.read_csv(find_dataset("Mumbai.csv"))
features = ["Price", "Area", "No. of Bedrooms"]
cluster_data = df[features].dropna().copy()
# Use a reproducible sample for quick silhouette calculations on larger files.
if len(cluster_data) > 2000:
    cluster_data = cluster_data.sample(2000, random_state=42)
scaler = StandardScaler()
X_scaled = scaler.fit_transform(cluster_data)
print("Records used:", len(cluster_data))
print("Features:", features)
```

### Program 2 - Python Code

```python
k_values = range(2, 7)
inertias, silhouettes = [], []
for k in k_values:
    model = KMeans(n_clusters=k, random_state=42, n_init=10)
    labels = model.fit_predict(X_scaled)
    inertias.append(model.inertia_)
    silhouettes.append(silhouette_score(X_scaled, labels))

fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].plot(list(k_values), inertias, marker="o")
axes[0].set_title("Elbow Method")
axes[0].set_xlabel("Number of Clusters (k)")
axes[0].set_ylabel("Inertia")
axes[1].plot(list(k_values), silhouettes, marker="o")
axes[1].set_title("Silhouette Scores")
axes[1].set_xlabel("Number of Clusters (k)")
axes[1].set_ylabel("Silhouette Score")
plt.tight_layout()
plt.show()
print(pd.DataFrame({"k": list(k_values), "Inertia": inertias, "Silhouette": silhouettes}).round(3))
```

### Program 3 - Python Code

```python
best_k = list(k_values)[int(np.argmax(silhouettes))]
final_model = KMeans(n_clusters=best_k, random_state=42, n_init=10)
cluster_labels = final_model.fit_predict(X_scaled)
clustered = cluster_data.copy()
clustered["Cluster"] = cluster_labels
print("Selected k:", best_k)
print("Cluster sizes:\n", clustered["Cluster"].value_counts().sort_index())
print("Cluster means in original units:\n", clustered.groupby("Cluster")[features].mean().round(2))

pca = PCA(n_components=2, random_state=42)
projection = pca.fit_transform(X_scaled)
plt.figure(figsize=(7, 5))
plt.scatter(projection[:, 0], projection[:, 1], c=cluster_labels, alpha=0.65)
plt.title("K-Means Clusters – PCA Projection")
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.tight_layout()
plt.show()
```

## Practical No. 9 - Data Visualization Using Tableau

This practical uses Tableau Public Web Authoring; no programming code is provided in the journal.
