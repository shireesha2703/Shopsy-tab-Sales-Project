# Shopsy-tab-Sales-Project

Based on your **Shopsy Tablet Market Analysis** project file, here’s a clean and professional **GitHub README.md** you can directly use (or slightly edit if needed):

---

#  Shopsy Tablet Market Analysis (EDA Project)

##  Project Overview

This project focuses on analyzing tablet products listed on the **Shopsy e-commerce platform**.
The goal is to understand pricing trends, brand performance, customer engagement, and the impact of discounts using **Exploratory Data Analysis (EDA)**.

The dataset was collected through **web scraping** and analyzed using Python libraries.

---

##  Domain

**E-commerce / Online Retail (Electronics – Tablets)**

The dataset includes product-level information such as:

* Brand
* MRP & Discounted Price
* Discount Percentage
* Customer Ratings
* Number of Reviews
* Product Specifications

---

##  Business Problem

An online electronics retailer wants to:

* Increase tablet sales
* Improve customer satisfaction
* Understand customer preferences

### Key Questions:

* Which tablet features drive higher engagement?
* How does price affect customer ratings and reviews?
* Which brands perform best in terms of popularity?
* Do discounts influence sales engagement?

---

##  Data Source

* Website Scraped: **Shopsy (Tablet category)**
* Data Type: Public product listing pages

### Tools Used for Scraping:

* Python Requests
* Selenium
* Pandas

Final cleaned dataset exported as **CSV/Excel** for analysis.

---

##  Dataset Columns

| Column Name   | Description                |
| ------------- | -------------------------- |
| company       | Brand of the tablet        |
| MRP           | Original price             |
| DiscountPrice | Price after discount       |
| Discount      | Discount percentage        |
| Rating        | Customer rating (out of 5) |
| Reviews       | Number of customer reviews |

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Selenium
* Requests

---

##  Analysis Performed

###  Univariate Analysis

* Distribution of prices, ratings, RAM, and brands
* Identified outliers in product prices
* Most tablets fall in **4GB–8GB RAM range**
* Market dominated by **Apple and Samsung**

###  Bivariate Analysis

* Price vs Rating Count
* Brand vs Average Ratings
* Brand vs Average Price
* No strong linear relationship between price and engagement

###  Multivariate Analysis

* Price trends across brands
* Engagement varies sharply across similar price ranges
* Premium vs budget brand comparison

---

##  Hypothesis Testing

**Finding:**

* Higher price does NOT significantly increase customer engagement
* Mid-priced tablets receive higher ratings and reviews

---

## 🔍 Key Insights

*  Market dominated by mid-priced tablets
*  Premium brands maintain higher prices (Apple, Acer)
*  4GB–8GB RAM models are most common
*  Mid-range tablets receive highest engagement
*  Discounts boost engagement mainly in mid & premium segments
*  Price does not directly drive popularity

---

##  Conclusion

* The tablet market shows a wide price range from budget to premium models
* Apple and Samsung lead in product presence
* Customer engagement is higher for affordable mid-range tablets
* Discounts play an important role in improving interaction
* Some missing values were found in technical and rating columns

```

---

##  How to Run

1. Clone the repository
2. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn selenium requests
```

3. Open the Jupyter Notebook and run the analysis

---

## Author

**Boddu Shireesha**
EDA Project – Tablet Market Analysis (Shopsy)
