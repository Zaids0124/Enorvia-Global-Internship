# Day 1: Set Up Tools & Choose a Dataset

## Dataset Overview
- **Dataset Name:** Sample - Superstore
- **File Name:** `Sample - Superstore.xls`
- **Sheets:** `Orders` (9,994 rows, 21 columns), `Returns` (296 rows, 2 columns), `People` (4 rows, 2 columns)

## Column Descriptions (Data Dictionary)

### 1. Orders Sheet
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| Row ID | Number | Unique serial number for each row |
| Order ID | Text | Unique ID assigned to each customer order |
| Order Date | Date | Date when the order was placed |
| Ship Date | Date | Date when the order was shipped |
| Ship Mode | Text | Shipping method used (e.g., Second Class) |
| Customer ID | Text | Unique ID for each customer |
| Customer Name | Text | Full name of the customer |
| Segment | Text | Customer type (Consumer, Corporate, Home Office) |
| Country | Text | Country where the order was placed |
| City | Text | City of the customer |
| State | Text | State of the customer |
| Postal Code | Number | ZIP/Postal code of the delivery address |
| Region | Text | Sales region (East, West, Central, South) |
| Product ID | Text | Unique ID for each product |
| Category | Text | Main product category (Furniture, Office Supplies, Technology) |
| Sub-Category | Text | Detailed product type (e.g., Bookcases, Chairs) |
| Product Name | Text | Exact name of the product |
| Sales | Number | Total sales revenue from the item |
| Quantity | Number | Number of units sold in the order line |
| Discount | Number | Discount percentage applied to the item | Profit
| Profit | Number | Net profit (or loss) earned from the item |

### 2. Returns Sheet
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| Returned | Text | Indicates whether the order was returned (`Yes`) |
| Order ID | Text | Unique ID of the returned order |

### 3. People Sheet
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| Person | Text | Name of the regional sales manager |
| Region | Text | Sales region managed by that person |

## 5 Business Questions
1. Which product Category and Sub-Category generate the highest total Sales and Profit?
2. Which Region and State bring in the most revenue and which ones are making losses?
3. How does giving a higher Discount affect overall Profit?
4. Which Ship Mode is used the most, and how many days does it usually take to ship orders?
5. Which Region or Category has the highest number of returned orders?
