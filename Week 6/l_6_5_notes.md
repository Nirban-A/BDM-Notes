# Business Data Management (Finance & Accounts): Inventories, COGS, and Inventory Valuation Study Notes

**Lecturer:** Siddharth Arora

**Topic:** Types of Inventories, Cost of Goods Sold (COGS), and Inventory Valuation Methods (FIFO, LIFO, Weighted Average)

**Lecture Link:** [Link to Lecture](https://youtu.be/jNvoO2FQkVA)

## 📝 Lecture Summary (At a Glance)

* **Definition of Inventory:** **Inventory** refers to the stock of goods and materials a business holds either to sell directly to customers or to process into finished products for sale.

* **Three Stages of Inventory:** Manufacturing inventories progress through three distinct stages: **Raw Materials**, **Work-in-Progress (WIP)**, and **Finished Goods**.

* **Importance of Valuation:** **Inventory Valuation** assigns a monetary value to ending inventory so financial statements remain accurate and consistent; changing valuation methods arbitrarily distorts financial reporting.

* **Cost of Goods Sold (COGS):** Measures the direct cost of producing or purchasing the goods sold during a period, calculated as $\text{Opening Inventory} + \text{Purchases} - \text{Closing Inventory}$.

* **Three Valuation Methods:** Organizations primarily use **FIFO (First-In, First-Out)**, **LIFO (Last-In, First-Out)**, or the **Weighted Average Method** to value closing inventory and calculate COGS.

* **Business Rationality & Consistency:** The choice of valuation method should logically match the business model (e.g., FIFO for perishables, LIFO for fast-changing fashion) and be applied **consistently** across periods.

* **Impact on Financial Statements:** Using the exact same sales and purchase data, FIFO, LIFO, and Weighted Average produce **different closing inventory values** and **different COGS**, making it vital for data analysts to understand which method a company uses.

## 1. What is Inventory & Types of Inventories

**Inventory** is the stock of goods and materials held by an organization for sale or production. In manufacturing, inventory moves through three stages:

* **Raw Materials:** Basic inputs purchased by the organization to be processed.

* **Work-in-Progress (WIP):** Goods that are partially completed and still undergoing processing.

* **Finished Goods:** Completed products ready to be sold to customers.

* *Example (Automobile Manufacturer):*

  * ***Raw Materials:** Steel and rubber used to build cars.*

  * ***Work-in-Progress (WIP):** A partially assembled car in its "skeleton" phase.*

  * ***Finished Goods:** The completed car shipped from the factory warehouse to the dealership showroom for customers to buy.*

## 2. Inventory Valuation and Cost of Goods Sold (COGS)

**Inventory Valuation** is the process of determining how much a company's remaining inventory is worth in monetary terms at the end of a financial period (month, quarter, or year).

* **Why It Matters:** Without accurate valuation of **Closing Inventory**, a business cannot accurately calculate its **Cost of Goods Sold (COGS)**, leading to distorted financial statements.

* **Cost of Goods Available for Sale:**

  $$
  \text{Cost of Goods Available for Sale} = \text{Opening Inventory} + \text{Purchases (including transportation costs)}
  $$

* **Cost of Goods Sold (COGS) Formula:**

  $$
  \text{COGS} = \text{Opening Inventory} + \text{Purchases} - \text{Closing Inventory}
  $$

* *Example (Bottle Trading Business):*

  * *A business starts with an **Opening Inventory** of 10 bottles, **Purchases** 100 bottles during the period (totaling 110 bottles available for sale), and has a **Closing Inventory** of 20 bottles left.*

  * *Total units sold =* $10 + 100 - 20 = 90$ *bottles. Assigning monetary costs to these units yields the **COGS**.*

## 3. Methods of Inventory Valuation

To demonstrate how the three primary valuation methods work, the lecturer uses a single running scenario:

* *Base Scenario:*

  * ***Opening Inventory:** 100 units at ₹5 each = ₹500*

  * ***Purchases:** 200 units at ₹7 each = ₹1,400*

  * ***Total Available for Sale:** 300 units (Total Cost = ₹1,900)*

  * ***Units Sold:** 150 units (sold at ₹15 each)*

  * ***Closing Inventory (Units):** $300 - 150 = 150$ units*

### A. FIFO (First-In, First-Out)

* **Assumption:** Goods purchased or acquired **first** are sold **first**. Therefore, remaining closing inventory consists of the **most recently purchased** items.

* **Calculation (Base Scenario):**

  * **COGS:** First 100 units from opening inventory ($\text{₹5}$) + 50 units from purchases ($\text{₹7}$):
    

    $$
    \text{COGS} = (100 \times \text{₹5}) + (50 \times \text{₹7}) = \text{₹500} + \text{₹350} = \text{₹850}
    $$

  * **Closing Inventory Value:** Remaining 150 units from the latest purchase ($\text{₹7}$):
    

    $$
    \text{Closing Inventory} = 150 \times \text{₹7} = \text{₹1,050}
    $$

* *Practical Example: A retail vendor selling **perishable items** like fruits and vegetables logically uses **FIFO**, because they must sell the oldest stock first before it spoils.*

### B. LIFO (Last-In, First-Out)

* **Assumption:** Goods purchased or produced **last** (most recently) are sold **first**. Therefore, remaining closing inventory consists of the **oldest** items.

* **Calculation (Base Scenario):**

  * **COGS:** All 150 sold units are taken from the latest purchase of 200 units ($\text{₹7}$):
    

    $$
    \text{COGS} = 150 \times \text{₹7} = \text{₹1,050}
    $$

  * **Closing Inventory Value:** Remaining 50 units from purchases ($\text{₹7}$) + original 100 units from opening inventory ($\text{₹5}$):
    

    $$
    \text{Closing Inventory} = (50 \times \text{₹7}) + (100 \times \text{₹5}) = \text{₹350} + \text{₹500} = \text{₹850}
    $$

* *Practical Example: A **fashion garment store** logically aligns with **LIFO**, because customers predominantly buy the most recent, trending fashion arrivals rather than older stock.*

### C. Weighted Average Method

* **Assumption:** Neither the oldest nor the newest goods are assumed to be sold first; instead, all available units are valued at a single **weighted average cost per unit**.

* **Calculation (Base Scenario):**

  * **Weighted Average Cost per Unit:**
    

    $$
    \text{Average Cost} = \frac{\text{Total Cost of Goods Available}}{\text{Total Units Available}} = \frac{\text{₹1,400} + \text{₹500}}{300} = \frac{\text{₹1,900}}{300} \approx \text{₹6.33 per unit}
    $$

  * **Closing Inventory Value:**
    

    $$
    \text{Closing Inventory} = 150 \times \text{₹6.33} = \text{₹950}
    $$

## 4. Comparison & Takeaways for Data Analysts

Comparing the three methods on the exact same business data highlights their direct impact on financial statements:

* **FIFO:** Closing Inventory = **₹1,050** | COGS = **₹850**

* **LIFO:** Closing Inventory = **₹850** | COGS = **₹1,050**

* **Weighted Average:** Closing Inventory = **₹950** (falls in between FIFO and LIFO)

* **Key Analytical Principles:**

  * **Consistency:** Organizations must adhere to accounting standards and apply their chosen valuation method **consistently** year over year, rather than switching frequently without justification.

  * **Analyst Due Diligence:** When analyzing financial statements, data analysts must identify *which* inventory valuation method is used, *why* it was chosen, and *how* it impacts reported profits and asset values.