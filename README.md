# ML-DS-Data
This repo is meant to be the source for ML and Data science projects.

1. To get the raw URL, open the CSV file on GitHub and click Raw
2. Replace the example URL with that link

```python
import pandas as pd

url = "https://raw.githubusercontent.com/OWNER/REPOSITORY/BRANCH/path/to/file.csv"
df = pd.read_csv(url)

print(df.head())
```
