# Zomato Bangalore - EDA

This is my second data analysis project. Used Zomato's Bangalore restaurant data to answer some questions that would actually matter if someone was opening a restaurant here — like which area to pick, whether online ordering is worth it, and what's a reasonable price point.

---

## Project Structure

```
├── Clean_Zomato.ipynb          # data cleaning
├── Zomato_EDA.ipynb            # analysis + charts
├── zomato_dataset.csv          # raw dataset
├── Zomato_cleaned_dataset.csv  # cleaned version (used for EDA)
```

---

## Dataset

- **Source:** [Zomato Bangalore Dataset – Kaggle](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants)
- **Size:** ~51,000 rows
- **Columns:** restaurant name, location, cuisines, cost for two, online order (yes/no), rating out of 5, votes, restaurant type

---

## What I Cleaned

The raw data was pretty messy. Few things I had to fix:

| Issue | What I did |
|-------|-----------------|
| Column names were confusing | Renamed `name` → `Restaurant_name`, `rate` → `rate(out_of_5)` |
| `menu_item` column was 75%+ empty lists | Dropped it |
| `rate` had strings like `'NEW'` and `'-'` instead of numbers | Replaced with NaN, filled with mean |
| `approx_cost` had commas (`"1,200"`) and was stored as string | Removed commas, converted to float |
| `approx_cost` had some missing values | Filled with median |
| Outliers in votes and cost | Checked with IQR + boxplot — turns out the high values were just genuinely popular/expensive restaurants, so I kept them |

---

## Questions I Looked At

1. Which location has the most restaurants? And which one actually makes the most money?
2. What does an average meal for two cost? Which areas are the most expensive?
3. Online vs offline orders — which is more common, and does it affect ratings?
4. Does spending more = better ratings?

---

## What I Found

### 1. Locations by Number of Restaurants
![plot1](plot1.png)

Whitefield leads with ~824 restaurants, followed by BTM and Electronic City. All major IT/residential zones so it makes sense.

Though if I was opening a restaurant — I'd think twice about Whitefield just because of how many are already there. Indiranagar or JP Nagar might be a smarter bet, less competition with still decent footfall.

---

### 2. Locations by Revenue
![plot2](plot2.png)

This one surprised me. Whitefield has the most restaurants but BTM makes the most total revenue (~₹20 lakh). BTM customers are clearly ordering more frequently or spending more per visit. Koramangala and Indiranagar are close behind.

So if I had to pick a location purely based on earning potential — BTM or Koramangala, not Whitefield.

---

### 3. Average Cost for Two by Location
![plot3](plot3.png)

Average across all of Bangalore is **₹554 for two people**. Sankey Road is way up at ₹2500+ — that's clearly the fine dining / premium zone. After the top 3-4 areas the cost drops sharply.

For anyone pricing their menu — ₹400–600 for two seems to be the comfortable range for most of Bangalore. Going above that only really works in places like MG Road or Lavelle Road where people already expect to pay more.

---

### 4. Online vs Offline Orders
![plot4](plot4.png)

59% of restaurants have online ordering enabled. Online orders also get slightly better ratings (3.72 vs 3.67 offline) — not a huge difference but it's there.

Honestly just enable online ordering. More than half the market is already there.

---

### 5. Cost vs Rating by Location
![plot5](plot5.png)

Higher price doesn't mean better ratings. Sankey Road is the most expensive but nowhere near the top on ratings. Some mid-range areas actually do better. So the rating is more about the restaurant itself — food, service — not the price tag.

---

## Key Takeaways

- BTM makes more revenue than Whitefield despite having fewer restaurants
- ₹554 is the average meal cost for two in Bangalore
- Sankey Road, MG Road, Lavelle Road = premium zones (₹1000+)
- Online ordering is already the majority — worth enabling
- Price and ratings have almost no correlation

---

## Conclusion

Honestly the most useful finding here is the BTM vs Whitefield thing. Most people would assume more restaurants = more business, but the revenue data says otherwise. BTM has a denser, more frequent customer base.

The other thing that stood out — expensive areas don't get better ratings. So there's no real advantage to opening in a premium location unless you're already targeting that crowd.

If I continue this project I'd want to look at which cuisine actually gets the best ratings, and whether certain restaurant types (cafe vs casual dining) perform differently across areas.

---

## Tools Used

- Python (Pandas, NumPy, Matplotlib)
- Google Colab

---

## Connect

- YouTube: [VaibhavBuilds](#) *(coming soon)*
- LinkedIn: [your-linkedin](#)
- GitHub: [your-github](#)
