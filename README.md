# Zepto Sales Analysis

## 📊 Project Overview
This project performs comprehensive **Exploratory Data Analysis (EDA)** on Zepto sales data to uncover business insights, identify trends, and provide actionable recommendations for sales optimization.

## 🎯 Objectives
- Clean and preprocess raw sales data
- Analyze sales patterns across categories, segments, and regions
- Identify top-performing products and customer segments
- Discover temporal trends and seasonality
- Generate visualizations for stakeholder reporting

## 📁 Project Structure
```
zepto-sales-analysis/
├── assignment.ipynb          # Main Jupyter Notebook with EDA
├── zepto_sales_raw.xlsx      # Raw sales data
├── README.md                 # Project documentation
└── cleaned_data/             # Output folder for cleaned datasets
```

## 🔧 Technologies Used
- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Visualization
- **Seaborn** - Statistical visualizations
- **Jupyter Notebook** - Interactive analysis
- **Excel** - Data storage

## 📋 Data Cleaning Steps
1. ✅ Replaced categorical inconsistencies (e.g., 'bevrage' → 'Beverages')
2. ✅ Converted mixed date formats to datetime
3. ✅ Filled missing City values with 'Unknown'
4. ✅ Removed rows with missing Delivery_Time
5. ✅ Removed duplicate order records

## 📈 Analysis Performed

### Univariate Analysis
- Distribution of numerical features (histograms with KDE)
- Frequency counts for categorical variables

### Bivariate Analysis
- **Category vs Sales** - Boxplots showing revenue distribution
- **Customer Segment vs Sales** - Bar charts of segment performance
- **City vs Sales** - Top 15 cities by revenue
- **Correlation Matrix** - Relationships between numerical features

### Time Series Analysis
- Daily sales trends with trend lines
- Monthly aggregation revealing seasonality patterns
- Identification of peak sales periods

### Multivariate Analysis
- Category × Customer Segment cross-tabulation
- Payment method analysis and distribution
- Geographic performance mapping

## 🔍 Key Findings

| Metric | Value |
|--------|-------|
| **Total Orders** | [Dataset Count] |
| **Total Revenue** | [Total Sales] |
| **Average Order Value** | [Mean Sales] |
| **Date Range** | [Start Date] - [End Date] |
| **Best Performing Category** | [Top Category] |
| **Best Performing Segment** | [Top Segment] |
| **Top City** | [Highest Revenue City] |

## 💡 Actionable Recommendations

1. **Focus on High-Revenue Categories** - Allocate more inventory and marketing resources to top-performing categories
2. **Expand in Top Cities** - Increase operational capacity in highest-performing geographic regions
3. **Segment-Specific Strategies** - Develop targeted loyalty programs for premium customer segments
4. **Optimize Delivery** - Invest in faster delivery times to improve customer satisfaction and repeat orders
5. **Payment Options** - Streamline and promote preferred payment methods to reduce cart abandonment

## 📊 Visualizations Included
- Sales distribution by category (boxplot)
- Revenue by customer segment (bar chart)
- Top 15 cities performance (horizontal bar)
- Daily sales trend (line plot with markers)
- Monthly sales aggregation (trend line)
- Category vs Segment interaction (grouped bar)

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd zepto-sales-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter openpyxl
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook assignment.ipynb
   ```

4. **Run all cells** to generate visualizations and insights

## 📌 Data Dictionary

| Column | Description |
|--------|-------------|
| **Order_ID** | Unique order identifier |
| **Order_Date** | Date of order placement |
| **Category** | Product category (Beverages, Dairy, Snacks, Fruits) |
| **Customer_Segment** | Type of customer (Cafe, Retailer, etc.) |
| **City** | Delivery location |
| **Total** | Order amount (sales value) |
| **Delivery_Time** | Days taken for delivery |
| **Payment_Method** | Mode of payment |

## 📝 Notes
- Missing values in City column replaced with 'Unknown'
- Date format conversion handled mixed datetime formats
- Outliers preserved to maintain business context
- All visualizations created with seaborn + matplotlib best practices

## 👤 Author
Sambit Kumar Singh

## 📧 Contact
For questions or suggestions, feel free to reach out.

---

**Last Updated:** April 2026
