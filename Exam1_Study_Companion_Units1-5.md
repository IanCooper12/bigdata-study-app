# CMP-SC 4350/7350 — Big Data Analytics
# EXAM 1 COMPREHENSIVE STUDY COMPANION: Units 1–5
### Prof. Abdelnasser Ouda | University of Missouri

> **Exam Focus:** Slide examples, major definitions, formulas, and being able to work through mathematical examples.
> **Priority:** Units 4–5 are the most heavily tested. Unit 3 is important (especially z-scores). Units 1–2 are lighter.

---

## TABLE OF CONTENTS

1. [Unit 1 — Introduction to Big Data (Light)](#unit-1)
2. [Unit 2 — Data Management and Wrangling (Light)](#unit-2)
3. [Unit 3 — Summary Measures (Moderate — Know Formulas & Examples)](#unit-3)
4. [Unit 4 — Probability and Statistical Inference (HEAVY)](#unit-4)
5. [Unit 5 — Regression Analysis (HEAVY)](#unit-5)
6. [Master Formula Sheet](#master-formula-sheet)
7. [Exam Quick-Reference Card](#exam-quick-reference-card)

---

# UNIT 1 — INTRODUCTION TO BIG DATA {#unit-1}
> **Priority: Lower** — Know definitions, the Vs, and the BI/BA/Data Science distinction.

---

## 1.1 Data Storage Units
Know the progression: Bit → Byte → KB → MB → GB → TB → PB → EB → ZB → YB

---

## 1.2 The "V" Definitions of Big Data

| Author / Source | Vs Added | Key Attributes |
|-----------------|----------|----------------|
| **Douglas Laney / Gartner (3Vs)** | Volume, Velocity, Variety | Original 3Vs from 2001/2004 |
| **IBM (4Vs)** | + Veracity | Uncertainty/trustworthiness of data |
| **Microsoft (6Vs)** | + Variability, Visibility | Complexity of dataset; need full picture |
| **Full Framework (9Vs / "32Vs")** | Data, BI, Stats domains | Comprehensive semantic definition |

### The Three Domain Framework (32Vs):

**Data Domain (syntactic):**
- Key V: **Volume** — the dominated attribute that exceeds current processing capacity

**Business Intelligence (BI) Domain:**
- Key Vs: **Visibility, Value, Verdict**
- Visibility = hindsight, insight, foresight
- Value = does data contain useful business info?
- Verdict = the decision made by the decision maker (most challenging to quantify)
- 5 BI questions: How to store, access, handle variety, process at scale, extract BI cost-effectively

**Statistics Domain:**
- Key Vs: **Veracity, Validity, Variability**
- Veracity = trustworthiness/certainty of data
- Validity = quality of data, logically sound, avoids bias
- Variability = data complexity/variation (Ratner: >50 variables = "Big Data")

> **Key Quote:** "ML + CC → BDA" — Machine Learning + Cloud Computing enables Big Data Analytics

---

## 1.3 Machine Learning (ML)

- **Definition (Arthur Samuel):** "Field of study that gives computers the ability to learn without being explicitly programmed"
- **Modern definition:** "An outgrowth of the intersection of computer science and statistics, aims to automatically learn to recognize complex patterns and make intelligent decisions based on existing datasets"
- **Rule-based system (GOFAI)** → ML (learning from data)
- ML is the **centerpiece** of BDA
- Principle: learning from data = trial and error + "Wisdom of Crowds" → aggregated trials reduce error

**4 Major Architectural Models for BDA:**
1. Massively parallel processing (e.g., EMC Greenplum, IBM Netezza)
2. In-memory database systems (Oracle Exalytics, SAP HANA, Spark)
3. MapReduce (Hadoop, Google File System)
4. Bulk Synchronous Parallel (Apache HAMA, Giraph)
5. **Cloud Computing (CC)** — 5th model, most cost-effective

---

## 1.4 Cloud Computing — 3S-4D-5C

| Category | Items |
|----------|-------|
| **3S — Service Models** | SaaS, PaaS, IaaS |
| **4D — Deployment Models** | Private, Public, Community, Hybrid |
| **5C — Characteristics** | On-demand, Broad network access, Resource pooling, Rapid elasticity, Measured service |

---

## 1.5 Business Intelligence vs. Business Analytics vs. Data Science

| Role | Analogy | Focus | Answers |
|------|---------|-------|---------|
| **Business Intelligence (BI)** | "Historian" | Current/past data; reports & dashboards | The **what** (happened) |
| **Business Analytics (BA)** | "Detective/Strategist" | Patterns, causes, reasons → action | The **why** and **how to act** |
| **Data Analytics / Data Science** | "Fortune Teller" | Statistics + ML → forecast future | The **what's next** |

Together they provide: **Hindsight** (BI) + **Insight** (BA) + **Foresight** (Data Science)

---

## 1.6 Overview of Business Analytics

| Type | Description | Key Question |
|------|-------------|-------------|
| **Descriptive** | Gather, organize, tabulate, visualize, summarize | "What has happened?" |
| **Predictive** | Statistical models to predict outcomes | "What could happen?" |
| **Prescriptive** | Optimization & simulation to advise | "What should we do?" |

- Descriptive Analytics = Business Intelligence
- Predictive: estimate sales, identify likely-to-respond customers, detect fraud
- Prescriptive: employee scheduling, product mix, investment portfolio

---

## 1.7 Data Concepts

**Key Terms:**
- **Entity** — a thing about which data is collected (customer, patient, car)
- **Characteristics** — unique properties of an entity (age, income, model)
- **Environment** — the eco-system in which the entity exists
- **Event** — significant business activity (store visit, doctor visit)
- **Behavior** — what entity does during an event
- **Outcome** — result (Boolean: Yes/No; Continuous: numeric; Class: type)
- **Observation** — measurement of an event = system of record
- **Dataset** — collection of observations (structured, unstructured, semi-structured)

---

## 1.8 Types of Data

| Type | Definition | Example |
|------|------------|---------|
| **Cross-sectional** | Record characteristic of many subjects at one point in time | NBA team wins this season |
| **Time series** | Collected over several time periods | Median home price monthly |
| **Structured** | Labeled attributes, easy to query, stored in tables | Database records |
| **Unstructured** | Continuous text, attributes not labeled, hard to query | Twitter feeds |
| **Semi-structured** | Mix of structured and unstructured | Email |

---

## 1.9 Variables and Scales of Measurement

### Variable Types:
- **Categorical (qualitative):** represent categories/labels; arithmetic not meaningful (e.g., marital status)
- **Numerical (quantitative):**
  - **Discrete** — countable values (points in a game)
  - **Continuous** — uncountable values within an interval (height)

### Four Scales of Measurement:

| Scale | Type | Key Feature | Operations | Example |
|-------|------|-------------|-----------|---------|
| **Nominal** | Categorical | Only categorize; no ranking | = or ≠ | Stock exchange (NYSE/Nasdaq) |
| **Ordinal** | Categorical | Can rank; differences not meaningful | =, ≠, <, > | Customer rating 1-5 |
| **Interval** | Numerical | Can rank AND find differences; zero is arbitrary | =, ≠, <, >, +, − | Temperature, time of day |
| **Ratio** | Numerical | All of interval PLUS true zero; ratios meaningful | All | Salary, rainfall, weight |

**Example from slides (ski resort):**
- Q1 (music streaming service) → **Nominal**
- Q2 (rate food 1-4) → **Ordinal**
- Q3 (time dining area should close) → **Interval**
- Q4 (money spent at lodge) → **Ratio**

### Exercises:
- Points scored in a football game → Numerical; **Discrete**
- Ethnic groups in classroom → **Categorical**
- Heights of 15-year-olds → Numerical; **Continuous**
- Puppy breed (Labrador/poodle/terrier) → **Nominal**
- Daily temperature in January → **Interval**
- Restaurant rating 1-4 → **Ordinal**
- Monthly rainfall → **Ratio**
- Birth year of 50 individuals → **Interval**
- Daily stock price → **Ratio**

---

## 1.10 Data File Formats

| Format | Description | Key Feature |
|--------|-------------|-------------|
| **Fixed-width** | Each column starts/ends at same position | Simple, smaller files |
| **Delimited (CSV)** | Columns separated by delimiter (comma) | Flexible column length |
| **XML** | User-defined markup tags enclose data | Verbose, larger files, readable |
| **HTML** | Tags define web page display | Web-focused, uses `<table>` etc. |
| **JSON** | Standard for human-readable data transmission | Less verbose than XML, faster parsing, wide language support |

**Example from slides (baseball players):**

XML format:
```xml
<Data>
  <Player><Name>Michael Trout</Name><Team>Angels</Team><Salary>39000000</Salary></Player>
  <Player><Name>Bryce Harper</Name><Team>Phillies</Team><Salary>36500000</Salary></Player>
  <Player><Name>David Price</Name><Team>Red Sox</Team><Salary>32000000</Salary></Player>
</Data>
```

JSON format:
```json
{
  "Player": [
    {"Name": "Michael Trout", "Team": "Angels", "Salary": "39000000"},
    {"Name": "Bryce Harper", "Team": "Phillies", "Salary": "36500000"},
    {"Name": "David Price", "Team": "Red Sox", "Salary": "32000000"}
  ]
}
```

---

## 1.11 Data Privacy, Ethics, and AI

**Three Key Principles of Data Privacy:**
1. **Confidentiality** — customer data/identity remains private (esp. medical, financial)
2. **Transparency** — data processing and automated decisions are transparent; risks understood
3. **Accountability** — reflective, systematic use of data; protections against unauthorized processing

**Data Ethics Two Key Considerations:**
1. **Human first** — human interests always outweigh institutional/commercial interests
2. **No biases** — algorithms should not absorb or amplify biases

**AI:**
- **AI** — creates machines capable of reasoning, natural language understanding, creativity
- **Deep Learning** — subset of AI for complex problems (image/speech recognition, NLP)
- **Generative AI** — creates new content (text, images, code, music) e.g., ChatGPT
- Risk: biased training data → biased outputs; AI models may create erroneous content

---

# UNIT 2 — DATA MANAGEMENT AND WRANGLING {#unit-2}
> **Priority: Lower** — Know key definitions, exercises, and the core concepts.

---

## 2.1 Key Definitions

| Term | Definition |
|------|------------|
| **Data wrangling** | Process of retrieving, cleansing, integrating, transforming, and enriching data to support analysis |
| **Data management** | Process an org. uses to acquire, organize, store, manipulate, and distribute data |
| **Relational database** | Consists of logically related tables (columns = fields/attributes; rows = records/tuples) |
| **DBMS** | Database Management System — software to define/manipulate data (Oracle, MySQL, SQL Server) |
| **ERD** | Entity-Relationship Diagram — schematic showing structure of data |
| **SQL** | Structured Query Language — uses SELECT (attributes), FROM (tables), WHERE (criteria) |
| **Data warehouse** | Central repository of data from multiple departments; "single version of the truth" |
| **Data mart** | Small-scale data warehouse; subset focused on one subject; uses star schema |
| **NoSQL** | "Not Only SQL" — nonrelational database for structured, semi-structured, unstructured data |

### ERD Relationships:
- **1:1** — One company, one CEO
- **1:M** — One department, many employees
- **M:N** — Many students, many courses (decomposed with intermediate entity)

### Star Schema (Data Mart):
- **Dimension table** — describes dimensions (customer, product, location, time)
- **Fact table** — quantitative facts about operations (center of star)

---

## 2.2 Data Inspection

- **Counting and sorting** are first tasks to assess data quality
- Helps detect missing values and verify dataset completeness
- Sorting reveals range of values for each variable

---

## 2.3 Missing Values

**Two Strategies:**

| Strategy | When to Use | Method |
|----------|-------------|--------|
| **Omission** (complete-case analysis) | Missing data minimal/few records | Delete observations with missing values |
| **Imputation** | Meaningful reason for missingness | Numerical → mean imputation; Categorical → most frequent category or "unknown" |

**Advanced imputation:** Regression-based imputation
- When outliers exist: use **median** over mean for imputation
- Some methods (decision trees) can handle missing values directly

**Subsetting:** Remove records with missing/low-quality data; focus on specific time periods; exclude irrelevant variables

### Example — Restaurant Reviews (Slide Example 1):
- 150-customer survey, ratings 1–7 on ambience, cleanliness, service, food
- Task: detect missing values, then apply omission AND imputation strategies

### Example — Organic Food Superstore (Slide Example 2):
- Catherine wants to identify college-educated millennials
- Tasks: subset by age (born 1981–1996 = millennials), education = college
- Compare profiles of female vs. male college-educated millennial customers

---

## 2.4 Transforming Numerical Data

### Binning:
- Converts numerical variables into categorical ones by grouping values into bins
- Bins = consecutive and nonoverlapping (each value in exactly one bin)
- **Equal-width:** divide range into equal intervals
- **Equal-frequency:** each bin contains same number of observations

**Why bin?**
- Reduces noise
- Limits outlier impact
- Required by some methods (e.g., naïve Bayes)

### Slide Example 3 — Binning (Organic Food Superstore):
- RFM analysis: Recency, Frequency, Monetary
- Bin customers into 5 equal-size groups (20% each), scored 1–5
- Spending: Bronze < $250; Silver $250–$999; Gold ≥ $1,000

### Mathematical Transformations:
- **Log transform** — for skewed variables (income, firm size, house prices) to reduce skew
- **Date transforms** — calculate age, extract birth month, determine season
- **Percentage** — to analyze trends over time

### Slide Example 4 — Mathematical Transformations (Organic Food Superstore):
- Generate year-to-year difference and % difference in spending
- Income is highly skewed → transform to natural log
- Convert birthdates to ages as of Jan 1, 2022
- Create birth-month variable for seasonal marketing

---

## 2.5 Transforming Categorical Data

### Category Reduction:
- Collapse infrequent categories into "Other" category
- Fewer parameters → better model performance
- Avoid categories with very few observations (creates errors in samples)

### Dummy Variables (Indicator/Binary Variables):
- Used to convert categorical variables into numerical for regression models
- **Value 1** = one category; **Value 0** = reference/benchmark category
- For a variable with **k categories → create k − 1 dummy variables**
- Results interpreted **relative to the reference category**

### Slide Example 5 — Category Reduction (Organic Food Superstore):
- Race variable has many categories; combine two least-frequent into "Other"

### Slide Example 6 — Dummy Variables (Organic Food Superstore):
- Channel variable: Web, SM (social media), TV, etc.
- Web = reference category (most common marketing tool)
- Create k−1 dummy variables for other channels

---

## 2.6 Appending and Merging Data

| Operation | What it Does | Mechanism |
|-----------|-------------|-----------|
| **Appending** | Adds new **rows** to existing dataset | Same format, different sources |
| **Merging** | Combines two datasets based on a **common variable** (key) | Common variable links datasets |

### Slide Example 7 — Appending (COVID-19 Testing):
- Epidemiologist collects data from 3 different public health districts
- Formats are similar but stored separately
- Consolidate (append) into one file
- Find: number of records; patients ≥60 years AND tested positive

### Slide Example 8 — Merging (Retail Customers):
- Manager wants purchase history + demographics
- Two separate datasets: RetailCustomers and RetailTransactions
- **CustID variable** provides the linkage
- Merge on CustID to combine demographic and transaction data

---

## 2.7 Key Exercises for Exam

**Data wrangling correct statements:** a, c, d (b = data modeling definition)

**SQL benefits:** b, c, d (a = describes NoSQL)

**Data warehouse vs. data mart:** a = INCORRECT (describes data mart); b, c, d = correct

**ERD relationships:**
- a. Manager to employees M:N (manager to multiple employees AND employee to multiple managers)
- b. Department to employee 1:M
- c. Company to CEO 1:1
- d. Adviser to student 1:M
- e. Golf course to member M:N

---

# UNIT 3 — SUMMARY MEASURES {#unit-3}
> **Priority: Moderate** — Know ALL formulas; be able to work z-score, boxplot, and example problems.

---

## 3.1 Key Definitions

| Term | Definition |
|------|------------|
| **Mean** | Arithmetic average; μ (population), x̄ (sample) |
| **Median** | Middle value when sorted; 50th percentile; resistant to outliers |
| **Mode** | Most frequently occurring value |
| **Percentile** | pth percentile = value below which ~p% of observations fall |
| **Quartiles** | Q1 (25th), Q2 (50th/median), Q3 (75th) |
| **Five-Number Summary** | Min, Q1, Median, Q3, Max |
| **Range** | Max − Min |
| **IQR** | Interquartile Range = Q3 − Q1 |
| **MAD** | Mean Absolute Deviation |
| **Variance** | Average squared deviations from mean |
| **Standard Deviation** | √Variance; same units as data |
| **CV** | Coefficient of Variation = SD/Mean; unit-free; compare across scales |
| **Sharpe Ratio** | (x̄ − Rf) / s; reward per unit of risk |
| **Covariance** | Direction of linear relationship between two variables; unit-dependent |
| **Correlation** | Direction AND strength; unit-free; −1 to +1 |
| **Z-Score** | (x − x̄) / s; how many SDs from mean; unitless |
| **Empirical Rule** | 68%/95%/~100% within ±1s/±2s/±3s (bell-shaped only) |
| **Outlier** | Observation far from others; z > 3 or < −3, or beyond boxplot fences |

---

## 3.2 All Formulas

### Measures of Location
| Measure | Population | Sample |
|---------|-----------|--------|
| **Mean** | μ = Σxᵢ / N | x̄ = Σxᵢ / n |

### Measures of Dispersion
| Measure | Population | Sample |
|---------|-----------|--------|
| **Range** | Max − Min | Max − Min |
| **IQR** | Q3 − Q1 | Q3 − Q1 |
| **MAD** | (1/N) Σ\|xᵢ − μ\| | (1/n) Σ\|xᵢ − x̄\| |
| **Variance** | σ² = (1/N) Σ(xᵢ − μ)² | s² = [1/(n−1)] Σ(xᵢ − x̄)² |
| **Std Dev** | σ = √σ² | s = √s² |
| **CV** | σ/μ | s/x̄ |

> **CRITICAL:** Sample variance uses **(n − 1)** in the denominator. Population uses **N**.

### Sharpe Ratio
```
Sharpe Ratio = (x̄ᵢ − Rf) / sᵢ
Where: x̄ᵢ = mean return; Rf = risk-free rate; sᵢ = std dev of investment
Higher Sharpe = better risk-adjusted return
```

### Covariance and Correlation
| Measure | Population | Sample |
|---------|-----------|--------|
| **Covariance** | σ_xy = (1/N) Σ(xᵢ−μₓ)(yᵢ−μᵧ) | s_xy = [1/(n−1)] Σ(xᵢ−x̄)(yᵢ−ȳ) |
| **Correlation** | ρ_xy = σ_xy / (σₓ · σᵧ) | r_xy = s_xy / (sₓ · sᵧ) |

### Z-Score and Outlier Detection
```
Z-Score: z = (x − x̄) / s
Outlier if: z > 3 or z < −3 (bell-shaped distributions only)

Boxplot Fences:
  Lower fence = Q1 − 1.5 × IQR
  Upper fence = Q3 + 1.5 × IQR
  Observations beyond fences = outliers
```

### Empirical Rule (Bell-Shaped Only)
```
x̄ ± 1s → ~68% of observations
x̄ ± 2s → ~95% of observations
x̄ ± 3s → ~100% of observations
```

---

## 3.3 Key Concepts

**Mean vs. Median:** If mean ≠ median → data likely contains outliers. Median is resistant; use when skewed.

**Why CV?** A larger SD may just mean a larger scale, not more variability.
- Variable A: mean=100, SD=10 → CV=10%
- Variable B: mean=10, SD=5 → CV=50%
- B is MORE variable relative to its mean

**Covariance vs. Correlation:**
- Covariance: direction only; unit-dependent; hard to interpret magnitude
- Correlation: direction AND strength; unit-free; ranges from −1 to +1

**Boxplot interpretation:**
- Longer right whisker → right-skewed (positive skew)
- Longer left whisker → left-skewed (negative skew)
- Points outside fences → outliers

---

## 3.4 Worked Examples (Know These for Exam!)

### Z-Score Example
Scores: 72, 78, 65, 85, 90, 55, 95, 70, 88, 82; mean = 78, s = 11.45

Z-score for 55: z = (55 − 78) / 11.45 = **−2.01** (not an outlier; |z| < 3)
Z-score for 95: z = (95 − 78) / 11.45 = **+1.48** (not an outlier)

### Boxplot / IQR Outlier Detection Example
Given dataset; Q1 = 25, Q3 = 75, IQR = 50:
- Lower fence = 25 − 1.5(50) = 25 − 75 = **−50**
- Upper fence = 75 + 1.5(50) = 75 + 75 = **150**
- Any value < −50 or > 150 is an outlier

### Sharpe Ratio Comparison
- Stock A: mean return = 12%, Rf = 2%, SD = 8% → Sharpe = (12−2)/8 = **1.25**
- Stock B: mean return = 15%, Rf = 2%, SD = 14% → Sharpe = (15−2)/14 = **0.93**
- **Stock A has better risk-adjusted performance** despite lower return

---

# UNIT 4 — PROBABILITY AND STATISTICAL INFERENCE {#unit-4}
> **Priority: HIGHEST** — Master every section, every formula, and every worked example.

---

## 4.1 Probability Concepts and Rules

### Core Definitions

| Term | Definition |
|------|------------|
| **Experiment** | Process resulting in one of several outcomes; actual outcome unknown in advance |
| **Sample Space (S)** | Set of all possible outcomes |
| **Event** | Any subset of the sample space |
| **Mutually exclusive** | Events share no common outcomes; if one occurs, others cannot |
| **Exhaustive** | Events include all possible outcomes in S |
| **Probability** | Numerical value 0 ≤ P(A) ≤ 1; sum of mutually exclusive exhaustive events = 1 |

**Types of Probability:**
- **Subjective** — based on personal judgment
- **Empirical** — based on observed frequency
- **Classical** — based on logical analysis

### Probability Rules — KEY FORMULAS

```
Complement:    P(Aᶜ) = 1 − P(A)

Addition Rule: P(A ∪ B) = P(A) + P(B) − P(A ∩ B)
  Note: If A and B are mutually exclusive → P(A ∩ B) = 0

Conditional:   P(A|B) = P(A ∩ B) / P(B)
               P(B|A) = P(A ∩ B) / P(A)

Multiplication: P(A ∩ B) = P(A|B) · P(B)

Independence:  A and B independent if P(A|B) = P(A)
               Equivalently: P(A ∩ B) = P(A) · P(B)
```

---

### Slide Examples — 4.1

**Example: Complement Rule**
- 37% of female attendees will purchase membership. P(A) = 0.37
- P(not purchasing) = P(Aᶜ) = 1 − 0.37 = **0.63**

**Example: Addition Rule — Statistics and Economics Grades**
- P(A in Stats) = 0.75; P(A in Econ) = 0.55; P(A in both) = 0.40
- a. P(A in at least one) = 0.75 + 0.55 − 0.40 = **0.90**
- b. P(A in neither) = 1 − 0.90 = **0.10**

**Example: Conditional Probability — Two Countries**
- P(A performs poorly) = 0.60; P(B performs poorly) = 0.25; P(both poor) = 0.16
- P(A poor | B poor) = 0.16 / 0.25 = **0.64**
- Since 0.64 > 0.60, B performing poorly positively influences A performing poorly

**Example: Multiplication Rule — Social Media and Loyalty**
- P(positive response) = 0.14; P(loyal | positive response) = 0.24
- P(positive AND loyal) = 0.24 × 0.14 = **0.0336**

**Example: Independence — Two Computers Crashing**
- P(Desktop crashes) = 0.02; P(Laptop crashes) = 0.06; P(both crash) = 0.0012
- P(Desktop | Laptop) = 0.0012 / 0.06 = 0.02 = P(Desktop)
- **Independent** — laptop crashing does NOT affect desktop crashing probability

---

## 4.2 Total Probability and Bayes' Theorem

```
Total Probability Rule:
P(A) = P(A ∩ B) + P(A ∩ Bᶜ)
     = P(A|B)·P(B) + P(A|Bᶜ)·P(Bᶜ)

Bayes' Theorem:
P(B|A) = P(A|B)·P(B) / [P(A|B)·P(B) + P(A|Bᶜ)·P(Bᶜ)]
```

**Key Concepts:**
- **Prior probability** — unconditional probability before new information
- **Posterior probability** — updated conditional probability using new information (Bayes' result)

### Slide Example — Lie Detector (Bayes' Theorem)

**Setup:**
- P(Truth) = 0.99; P(Lie) = P(Tᶜ) = 0.01
- P(Detect lie | Lie is told) = 0.95
- P(Detect lie | Truth is told) = 0.005

**Question:** If the test detects a lie, what is the probability the person was actually telling the truth?

**Solution using Bayes' Table:**

| | Prior P | Conditional P(D|·) | Joint P(D∩·) | Posterior P(·|D) |
|--|---------|-------------------|--------------|-----------------|
| Truth (T) | 0.99 | P(D\|T) = 0.005 | 0.99 × 0.005 = **0.00495** | 0.00495/0.01445 = **0.3426** |
| Lie (Tᶜ) | 0.01 | P(D\|Tᶜ) = 0.95 | 0.01 × 0.95 = **0.00950** | 0.00950/0.01445 = **0.6574** |
| **Total** | 1.00 | | P(D) = **0.01445** | 1.00 |

**Answer:** P(Truth | Detected lie) = **0.3426** (34.26% chance the person was telling the truth)

---

## 4.3 Discrete Random Variables

### Formulas:
```
Expected Value (Mean):   E(X) = μ = Σ xᵢ · P(X = xᵢ)
Variance:               Var(X) = σ² = Σ (xᵢ − μ)² · P(X = xᵢ)
Standard Deviation:     SD(X) = σ = √Var(X)
```

**Conditions:**
- Each probability: 0 ≤ P(X = x) ≤ 1
- Sum of all probabilities: ΣP(X = x) = 1

### Slide Example — Coin Toss (2 flips)
X = number of heads; Outcomes: {HH, HT, TH, TT}
- P(X=0) = 1/4, P(X=1) = 2/4 = 1/2, P(X=2) = 1/4
- E(X) = 0(1/4) + 1(1/2) + 2(1/4) = **1** head expected
- Interpretation: over many trials of 2 flips, average ~1 head per trial

### Slide Example — Car Dealership Bonus (Juan Jimenez)
Bonus: $10,000 (p=0.15), $6,000 (p=0.25), $3,000 (p=0.40), $0 (p=0.20)

**Calculation table:**

| xᵢ ($1,000s) | P(X=xᵢ) | xᵢ·P | (xᵢ−μ)²·P |
|-------------|---------|------|----------|
| 10 | 0.15 | 1.5 | (10−4.2)²×0.15 = 5.05 |
| 6 | 0.25 | 1.5 | (6−4.2)²×0.25 = 0.81 |
| 3 | 0.40 | 1.2 | (3−4.2)²×0.40 = 0.58 |
| 0 | 0.20 | 0 | (0−4.2)²×0.20 = 3.53 |
| **Total** | 1.00 | **μ = 4.2** | **σ² = 9.97** |

**Answers:**
- a. E(X) = **$4,200**
- b. Var(X) = 9.97 (in $1,000² units); SD(X) = √9.97 = **$3,158**
- c. For 25 employees: $4,200 × 25 = **$105,000** expected total bonuses

---

## 4.4 Binomial Distribution

### When to Use:
- n independent, identical trials (Bernoulli process)
- Each trial: success (p) or failure (1−p)
- X = number of successes

### Formulas:
```
P(X = x) = C(n,x) · pˣ · (1−p)ⁿ⁻ˣ
          = [n! / (x!(n−x)!)] · pˣ · (1−p)ⁿ⁻ˣ

Mean:      E(X) = μ = np
Variance:  Var(X) = σ² = np(1−p)
```

### Excel/R Functions:
- `BINOM.DIST(x, n, p, FALSE)` = P(X = x) exactly
- `BINOM.DIST(x, n, p, TRUE)` = P(X ≤ x) cumulative
- R: `dbinom(x, n, p)` / `pbinom(x, n, p)`

### Slide Example — Web Features (n=5, p=0.30)
- a. P(none react positively) = P(X=0) = [5!/(0!5!)] × 0.30⁰ × 0.70⁵ = **0.1681**
- b. E(X) = np = 5 × 0.30 = **1.5 adults**

### Slide Example — Facebook Users (n=100, p=0.68)
- a. P(X = 70) = BINOM.DIST(70, 100, 0.68, FALSE) = **0.0791**
- b. P(X ≤ 70) = BINOM.DIST(70, 100, 0.68, TRUE) = **0.7007**
- c. P(X ≥ 70) = 1 − BINOM.DIST(69, 100, 0.68, TRUE) = **0.3784**

---

## 4.5 Poisson Distribution

### When to Use (Poisson Process):
- Number of events over time or space
- Events can be 0, 1, 2, ... with no upper limit
- Successes in disjoint intervals are independent
- Probability proportional to interval length and constant for equal-length intervals

### Formula:
```
P(X = x) = (e⁻ᵘ · μˣ) / x!

Where: μ = mean number of events per interval; e ≈ 2.718

Mean: E(X) = μ
Variance: Var(X) = μ
(Note: For Poisson, mean = variance)
```

### Excel/R Functions:
- `POISSON.DIST(x, μ, FALSE)` = P(X = x) exactly
- `POISSON.DIST(x, μ, TRUE)` = P(X ≤ x) cumulative
- R: `dpois(x, μ)` / `ppois(x, μ)`

### Slide Example — Starbucks Customer Visits (μ = 18/month)
- Rate = 18/30 = 0.6 visits/day
- a. Expected visits in 5-day period: μ₅ = 0.6 × 5 = **3 visits**
- b. P(exactly 5 visits in 5 days): P(X=5) with μ=3 → use software

### Slide Example — EV Charging Stations (1.5/day)
- Weekly mean: μ = 1.5 × 7 = **10.5**
- a. P(X ≤ 10) = POISSON.DIST(10, 10.5, TRUE) = **0.5207**
- b. P(X = 10) = POISSON.DIST(10, 10.5, FALSE) = **0.1236**

---

## 4.6 Normal Distribution

### Key Properties:
- Bell-shaped, symmetric about mean μ
- Described by mean μ and standard deviation σ
- Probabilities = area under the curve

### Formulas:
```
Standard Normal (Z):  Z = (X − μ) / σ   [converts X to z-score]
Inverse:              X = μ + Z · σ      [converts z back to X]
```

### Excel/R Functions:
- `NORM.DIST(x, μ, σ, TRUE)` = P(X ≤ x)
- `NORM.DIST(x, μ, σ, FALSE)` = height of PDF at x
- `NORM.INV(p, μ, σ)` = x given P(X < x) = p
- R: `pnorm(x, μ, σ)`, `qnorm(p, μ, σ)`

### Z-Score Examples (from slides):
P(Z ≤ 1.52) = 0.9357
P(Z ≤ −1.96) = 0.0250
P(1.52 ≤ Z ≤ 1.96) = 0.9750 − 0.9357 = **0.0393**

### Slide Example — Management Aptitude Exam (μ=72, σ=8)

**Part a: P(score > 60)**
```
z = (60 − 72) / 8 = −12/8 = −1.5
P(X > 60) = P(Z > −1.5) = 1 − P(Z ≤ −1.5) = 1 − 0.0668 = 0.9332
```

**Part b: P(68 ≤ score ≤ 84)**
```
z₁ = (68 − 72)/8 = −0.5;  z₂ = (84 − 72)/8 = 1.5
P(68 ≤ X ≤ 84) = P(−0.5 ≤ Z ≤ 1.5) = P(Z ≤ 1.5) − P(Z ≤ −0.5)
             = 0.9332 − 0.3085 = 0.6247
```

**Part c: Find x such that P(X < x) = 0.90 (90th percentile)**
```
Look up 0.90 in z-table → z = 1.28
x = 72 + 1.28 × 8 = 72 + 10.24 = 82.24
```

**Part d: Find x such that P(X < x) = 0.25 (25th percentile)**
```
Look up 0.25 in z-table → z = −0.67
x = 72 + (−0.67) × 8 = 72 − 5.36 = 66.64
```

---

## 4.7 Sampling Distributions

### Key Concepts:
- **Parameter** — constant value of the population (e.g., μ)
- **Statistic** — value calculated from a sample (e.g., X̄)
- **Estimator** — statistic used to estimate a parameter
- **Unbiased** — E(X̄) = μ (sample mean equals population mean on average)

### Sampling Distribution of X̄:
```
E(X̄) = μ                     (unbiased estimator of μ)
Var(X̄) = σ²/n                 (variance of sample mean)
se(X̄) = σ/√n                  (standard error = SD of sample mean)

Test statistic: z = (x̄ − μ) / (σ/√n)
```

### Central Limit Theorem (CLT):
> "The sum or average of a large number of independent observations from the same distribution has an approximately **normal distribution**, regardless of the shape of the original distribution."
- Use normal approximation when **n ≥ 30**

### Slide Example — Pizza Diameters (μ=16, σ=0.8)
- a. n=2: E(X̄) = 16; se(X̄) = 0.8/√2 = **0.57**
- b. n=4: E(X̄) = 16; se(X̄) = 0.8/√4 = **0.40**
- Interpretation: Larger sample → smaller standard error → less variability in estimates

### Slide Example — Coffee Spending (Before campaign: μ=$4.18, σ=$0.84, n=50)
- After campaign: x̄ = $4.26
- se(X̄) = 0.84/√50 = 0.1188
- z = (4.26 − 4.18)/0.1188 = 0.67
- P(X̄ ≥ 4.26) = P(Z ≥ 0.67) = 1 − 0.7486 = **0.2514** (25.14% chance)

### Sampling Distribution of Sample Proportion P̂:
```
E(P̂) = p                      (unbiased estimator of p)
se(P̂) = √[p(1−p)/n]
Normal approximation valid when: np ≥ 5 and n(1−p) ≥ 5

Test statistic: z = (p̂ − p) / √[p(1−p)/n]
```

### Slide Example — Cyber Attacks (p=0.55, n=100)
- a. E(P̂) = 0.55; se(P̂) = √[0.55×0.45/100] = **0.0497**
- b. P(P̂ > 0.57) = P(Z > (0.57−0.55)/0.0497) = P(Z > 0.40) = 1 − 0.6554 = **0.3446**

---

## 4.8 Confidence Intervals

### Core Concept:
A CI provides a range of values that, with a certain level of confidence, contains the unknown population parameter.

**Format:** Point Estimate ± Margin of Error

**Confidence level:** 100(1−α)%; α = probability of NOT containing the parameter

### CI for Population Mean μ (σ KNOWN — use z):
```
x̄ ± z_{α/2} · (σ/√n)

Common z values:
  90% CI: z_{α/2} = 1.645
  95% CI: z_{α/2} = 1.96
  99% CI: z_{α/2} = 2.576
```

### CI for Population Mean μ (σ UNKNOWN — use t):
```
x̄ ± t_{α/2, df} · (s/√n)
Where df = n − 1
```

### CI for Population Proportion p:
```
p̂ ± z_{α/2} · √[p̂(1−p̂)/n]
Valid when: np̂ ≥ 5 and n(1−p̂) ≥ 5
```

### What affects CI width?
- Wider CI: larger σ, smaller n, higher confidence level
- Narrower CI (more precise): larger n, smaller σ, lower confidence level

---

### Slide Examples — Confidence Intervals

**Example: Cereal Box Weight (σ known)**
- n=25, x̄=1.02 lb, σ=0.03 lb; 95% CI
- 1.02 ± 1.96 × (0.03/√25) = 1.02 ± 1.96 × 0.006 = 1.02 ± 0.012
- **95% CI: [1.008, 1.032] pounds**

**Example: IQ Test (σ=15 known, n=22, x̄=106)**
- 90% CI: 106 ± 1.645 × (15/√22) = 106 ± 5.26 = **[100.74, 111.26]** → does NOT contain 100
- 99% CI: 106 ± 2.576 × (15/√22) = 106 ± 8.24 = **[97.76, 114.24]** → DOES contain 100
- Interpretation: At 90%, the firm's average IQ is significantly above 100; at 99%, we cannot say so

**Example: Amazon Prime Customers (σ unknown)**
- n=100, x̄=$1306.94, s=$336.14; 95% CI
- df = 99; t_{0.025, 99} = 1.984
- 1306.94 ± 1.984 × (336.14/√100) = 1306.94 ± 66.70
- **95% CI: [$1,240.24, $1,373.64]**

**Example: Hybrid SUV — Proportion CI**
- n=25, 7 of 25 get > 50 mpg; p̂ = 7/25 = 0.28
- 90% CI (z=1.645): 0.28 ± 1.645 × √[0.28×0.72/100] = 0.28 ± 0.148 = **[13.2%, 42.8%]**
- 99% CI (z=2.576): 0.28 ± 2.576 × √[0.28×0.72/100] = 0.28 ± 0.231 = **[4.9%, 51.1%]**
- Note: Higher confidence = wider interval (less precise)

---

## 4.9 Hypothesis Testing

### Core Concepts:
- **H₀ (Null hypothesis)** — the status quo; contains =, ≤, or ≥
- **H_A (Alternative hypothesis)** — what we wish to establish; contains ≠, >, or <
- **One-tailed test** — uses < or > in H_A
- **Two-tailed test** — uses ≠ in H_A

### Type I and Type II Errors:

| Decision | H₀ is True | H₀ is False |
|----------|-----------|------------|
| **Reject H₀** | Type I Error (α) ❌ | Correct ✓ |
| **Do NOT reject H₀** | Correct ✓ | Type II Error (β) ❌ |

> For a fixed sample size: reducing α increases β and vice versa. Both reduced only by increasing n.

### Test Statistics:
```
When σ is known:    z = (x̄ − μ₀) / (σ/√n)
When σ is unknown:  t_{df} = (x̄ − μ₀) / (s/√n),  df = n−1

For proportion:     z = (p̂ − p₀) / √[p₀(1−p₀)/n]
```

### p-Value Decision Rule:
```
p-value < α  →  REJECT H₀
p-value ≥ α  →  FAIL TO REJECT H₀ (do NOT say "accept H₀")
```

### p-Value Calculation:
| H_A | p-value |
|-----|---------|
| H_A: μ > μ₀ (right-tailed) | P(Z ≥ z) or P(T ≥ t) |
| H_A: μ < μ₀ (left-tailed) | P(Z ≤ z) or P(T ≤ t) |
| H_A: μ ≠ μ₀ (two-tailed) | 2·P(Z ≥ \|z\|) or 2·P(T ≥ \|t\|) |

### The Four-Step Procedure:
1. **State H₀ and H_A** (identify parameter, one- or two-tailed, equality in H₀)
2. **Specify significance level α** (typically 0.01, 0.05, or 0.10)
3. **Calculate test statistic and p-value**
4. **State conclusion** (reject or fail to reject; interpret in context)

---

### Slide Examples — Hypothesis Testing

**Example: Back-to-School Spending (σ known, two-tailed)**
- H₀: μ = 606.40; H_A: μ ≠ 606.40; α = 0.05
- n=30, x̄=622.85, σ=65
- z = (622.85 − 606.40) / (65/√30) = 16.45/11.87 = **1.3862**
- p-value = 2 × P(Z ≥ 1.3862) = 2 × 0.0823 = **0.1647**
- Since 0.1647 > 0.05 → **Do NOT reject H₀**
- Conclusion: Cannot conclude spending differs from $606.40

**Example: Monthly Grocery Expenses (σ unknown, left-tailed)**
- H₀: μ ≥ 450; H_A: μ < 450; α = 0.05
- n=45, x̄=435.18, s=65.86
- t₄₄ = (435.18 − 450) / (65.86/√45) = −14.82/9.82 = **−1.51**
- p-value = P(T₄₄ ≤ −1.51) ≈ **0.07**
- Since 0.07 > 0.05 → **Fail to reject H₀**
- Conclusion: Cannot show grocery expenses are less than $450

**Example: Study Hours — University vs. 1961 Average (left-tailed)**
- H₀: μ ≥ 24; H_A: μ < 24; α = 0.05
- n=35, x̄=16.3714, s=7.2155
- t₃₄ = (16.3714 − 24) / (7.2155/√35) = −7.6286/1.2196 = **−6.255**
- p-value = P(T₃₄ ≤ −6.255) ≈ **2.013 × 10⁻⁷** (extremely small)
- Since p-value ≪ 0.05 → **Reject H₀**
- Conclusion: Average study time is significantly less than 24 hours per week

**Example: Environmental Lifestyle Change (proportion, left-tailed)**
- H₀: p ≥ 0.40; H_A: p < 0.40; α = 0.05
- n=180, x=67 households; p̂ = 67/180 = 0.3722
- z = (0.3722 − 0.40) / √[0.40×0.60/180] = −0.0278/0.0365 = **−0.7607**
- p-value = P(Z ≤ −0.7607) = **0.2234**
- Since 0.2234 > 0.05 → **Fail to reject H₀**
- Conclusion: Data do NOT support the claim that fewer than 40% changed lifestyles

**Example: Remote Work Preference in Ohio (proportion, two-tailed)**
- H₀: p = 0.68; H_A: p ≠ 0.68; α = 0.10
- n=200, x=124; p̂ = 124/200 = 0.62
- z = (0.62 − 0.68) / √[0.68×0.32/200] = −0.06/0.0330 = **−1.819**
- p-value = 2 × P(Z ≤ −1.819) = **0.0689**
- Since 0.0689 < 0.10 → **Reject H₀**
- Conclusion: Ohio proportion significantly differs from national 68%

---

## 4.10 Two-Sample Tests

### Independent Samples:
- Samples are unrelated; one does not influence the other
- Testing the difference in two population means: μ₁ − μ₂

**When variances are UNKNOWN and EQUAL (σ₁² = σ₂²):**
```
Pooled variance: sp² = [(n₁−1)s₁² + (n₂−1)s₂²] / (n₁+n₂−2)
Test statistic:  t_{df} = (x̄₁ − x̄₂ − d₀) / √[sp²(1/n₁ + 1/n₂)]
df = n₁ + n₂ − 2
```

**When variances are UNKNOWN and UNEQUAL (σ₁² ≠ σ₂²):**
```
Test statistic:  t_{df} = (x̄₁ − x̄₂ − d₀) / √(s₁²/n₁ + s₂²/n₂)
df = [(s₁²/n₁ + s₂²/n₂)²] / [(s₁²/n₁)²/(n₁−1) + (s₂²/n₂)²/(n₂−1)]
```

### Slide Example — Gold vs. Oil Industry Returns (two-tailed, unequal variances)
- H₀: μ₁ − μ₂ = 0; H_A: μ₁ − μ₂ ≠ 0; α = 0.05
- n₁=n₂=10 firms; test statistic = **−0.3023**; p-value = **0.7661**
- Since 0.7661 > 0.05 → **Fail to reject H₀**
- Conclusion: Average returns in gold and oil do not significantly differ

---

### Matched-Pairs (Dependent Samples):
- Observations are intentionally paired (before-after, adjacent plots)
- Computes D = X₁ − X₂ for each pair; tests the mean difference μ_D

```
Test statistic: t_{df} = (d̄ − d₀) / (s_D/√n)
df = n − 1
d̄ = mean of differences; s_D = std dev of differences
```

**Hypotheses (typically d₀ = 0):**
- Two-tailed: H₀: μ_D = 0 vs. H_A: μ_D ≠ 0
- Right-tailed: H₀: μ_D ≤ 0 vs. H_A: μ_D > 0
- Left-tailed: H₀: μ_D ≥ 0 vs. H_A: μ_D < 0

### Slide Example — Safety Program Effectiveness (right-tailed, matched-pairs)
- 12 plants; D = Hours_Before − Hours_After
- H₀: μ_D ≤ 0; H_A: μ_D > 0 (program reduces hours lost → D > 0)
- Test statistic = **2.946898**; p-value = **0.006641**
- Since p-value < 0.05 → **Reject H₀**
- Conclusion: Safety program significantly reduced hours lost due to accidents

---

# UNIT 5 — REGRESSION ANALYSIS {#unit-5}
> **Priority: HIGHEST** — Know the model, interpretation, prediction, and goodness-of-fit measures.

---

## 5.1 Simple Linear Regression (SLR)

### The Model:
```
Population model:   y = β₀ + β₁x + ε
Sample equation:    ŷ = b₀ + b₁x

Where:
  β₀, b₀ = intercept
  β₁, b₁ = slope
  ε = random error term
  ŷ = predicted (fitted) value
  e = y − ŷ = residual (observed − predicted)
```

### Ordinary Least Squares (OLS):
- Method to estimate b₀ and b₁
- **Minimizes the Sum of Squared Errors (SSE):** SSE = Σ(y − ŷ)² = Σe²

### Formulas:
```
b₁ (slope) = Σ(xᵢ − x̄)(yᵢ − ȳ) / Σ(xᵢ − x̄)²  = s_xy / s²_x
b₀ (intercept) = ȳ − b₁ · x̄
```

### Interpretation:
- **b₁:** For a one-unit increase in x, ŷ changes by b₁ units (holding other variables constant)
- **b₀:** Predicted value of y when x = 0

---

### Slide Example — College Scorecard (Earnings vs. Cost)
- Regression: **Earnings_hat = 28,375.4051 + 0.7169 × Cost**
- Prediction: If Cost = $25,000:
  - Earnings_hat = 28,375.4051 + 0.7169 × 25,000 = **$46,297**

### Slide Example — GPA vs. GRE Score
- Sample regression: **GPA_hat = 0.4256 + 0.0041 × GRE**
- Prediction: GRE = 710
  - GPA_hat = 0.4256 + 0.0041 × 710 = **3.35**

---

## 5.2 Multiple Linear Regression (MLR)

### The Model:
```
y = β₀ + β₁x₁ + β₂x₂ + ... + βₖxₖ + ε
ŷ = b₀ + b₁x₁ + b₂x₂ + ... + bₖxₖ
```

**bᵢ interpretation:** Change in ŷ for a one-unit increase in xᵢ, **holding all other predictors constant** (partial effect).

### Dummy Variables in Regression:
- Categorical variables → converted to 0/1 dummy variables
- For k categories → create **k−1** dummy variables
- Reference (benchmark) category has d = 0 for all dummies
- Coefficient on dummy = predicted difference relative to reference category

---

### Slide Example — College Scorecard (Full MLR)
Model: **Earnings_hat = β₀ + β₁Cost + β₂Grad + β₃Debt + β₄City**
(City = 1 if city, 0 = non-city)

**Coefficient Interpretations (holding all others constant):**
1. β₁ ≈ 0.43: +$1 in annual cost → earnings increase by **$0.43**
2. β₂ ≈ 178.10: +1% graduation rate → earnings increase by **$178.10**
3. β₃ ≈ 141.48: +1% students paying down debt → earnings increase by **$141.48**
4. β₄ ≈ 2,526.79: City college grads earn **$2,526.79 more** than non-city (reference)

**Prediction:** Cost=$25,000, Grad=60%, Debt=80%, City=1
- Earnings_hat = [calculated from equation] ≈ **$46,297** (see Excel output)

### Exercise Example — Car Prices
**Equation:** Price_hat = 21,618.76 − 1,021.82·Age − 0.029956·Miles

- **Slope of Age = −1,021.82:** For each additional year of age, predicted price decreases by **$1,021.82**, holding miles constant.
- **Prediction** (Age=5, Miles=65,000):
  - Price_hat = 21,618.76 − 1,021.82(5) − 0.029956(65,000) = 21,618.76 − 5,109.10 − 1,947.14 = **$14,562.52**

---

## 5.3 Goodness-of-Fit Measures

### Three Key Measures:

**1. Standard Error of the Estimate (Sₑ):**
```
Sₑ = standard deviation of residuals
Sₑ → 0: predictions are very close to actual values (better fit)
Sₑ = ∞: terrible fit
```
- On average, predictions are within ±Sₑ of actual values

**2. Coefficient of Determination (R²):**
```
R² = proportion of variation in y explained by the model
0 ≤ R² ≤ 1
Higher R² = better fit
Example: R² = 0.72 means 72% of variation in y is explained; 28% unexplained
```
> **Limitation:** R² ALWAYS increases (or stays same) when you add a new variable, even if irrelevant.

**3. Adjusted R²:**
```
Adjusted R² accounts for number of predictor variables in the model
Adjusted R² increases only when new variable IMPROVES the model
Adjusted R² DECREASES when new variable does NOT contribute to the fit
Use adjusted R² to compare models with different numbers of predictors
Higher adjusted R² = better model
```

### Comparing Models:
- When R² increases AND Adjusted R² increases → new variable contributes
- When R² increases BUT Adjusted R² decreases → new variable is NOT helpful

---

### Slide Example — Debt Payments (Sₑ and R² comparison)
Two models:
1. **Simple LR:** Only median income as predictor
2. **Multiple LR:** Median income + unemployment rate

- Compare Sₑ: lower Sₑ = better fit
- Compare R² and adjusted R²: both should be higher for better model
- Conclusion: Multiple LR model provides better fit (lower Sₑ, higher adjusted R²)

### Exercise — MLB Winning Percentage (Baseball)
Build 3 models:
1. **Model 1:** BA (batting average) only
2. **Model 2:** ERA (earned run average) only
3. **Model 3:** BA + ERA

Compare all three using Sₑ, R², and adjusted R² to find best model.
Prediction: Use preferred model with BA=0.25, ERA=4 to predict winning percentage.

---

## Summary: Regression Key Points

| Concept | Key Takeaway |
|---------|-------------|
| OLS | Minimizes SSE = Σ(y − ŷ)² |
| Slope b₁ | Change in ŷ per unit increase in x (holding others constant) |
| Intercept b₀ | Predicted y when x = 0 |
| Residual e | e = y − ŷ; observed minus predicted |
| Sₑ | Std dev of residuals; smaller is better |
| R² | % of variation in y explained; always increases with more variables |
| Adjusted R² | Better for comparing models of different sizes; can decrease |
| Dummy variable | 0/1 for categories; k−1 dummies for k categories; coefficient = difference vs. reference |

---

# MASTER FORMULA SHEET {#master-formula-sheet}

## Unit 3 Formulas

| Formula | Equation |
|---------|----------|
| Population Mean | μ = Σxᵢ / N |
| Sample Mean | x̄ = Σxᵢ / n |
| Range | Max − Min |
| IQR | Q3 − Q1 |
| Population Variance | σ² = (1/N) Σ(xᵢ − μ)² |
| Sample Variance | s² = [1/(n−1)] Σ(xᵢ − x̄)² |
| Population SD | σ = √σ² |
| Sample SD | s = √s² |
| CV | s/x̄ (sample) or σ/μ (population) |
| Sharpe Ratio | (x̄ − Rf) / s |
| Sample Covariance | s_xy = [1/(n−1)] Σ(xᵢ−x̄)(yᵢ−ȳ) |
| Sample Correlation | r_xy = s_xy / (sₓ · sᵧ) |
| Z-Score | z = (x − x̄) / s |
| Outlier (z-method) | \|z\| > 3 |
| Lower fence (boxplot) | Q1 − 1.5 × IQR |
| Upper fence (boxplot) | Q3 + 1.5 × IQR |

## Unit 4 Formulas

| Formula | Equation |
|---------|----------|
| Complement | P(Aᶜ) = 1 − P(A) |
| Addition Rule | P(A∪B) = P(A) + P(B) − P(A∩B) |
| Conditional | P(A\|B) = P(A∩B)/P(B) |
| Multiplication | P(A∩B) = P(A\|B)·P(B) |
| Independence | P(A\|B) = P(A) or P(A∩B) = P(A)·P(B) |
| Total Probability | P(A) = P(A\|B)P(B) + P(A\|Bᶜ)P(Bᶜ) |
| Bayes' Theorem | P(B\|A) = P(A\|B)P(B) / [P(A\|B)P(B)+P(A\|Bᶜ)P(Bᶜ)] |
| E(X) discrete | μ = Σ xᵢ P(X=xᵢ) |
| Var(X) discrete | σ² = Σ(xᵢ−μ)²P(X=xᵢ) |
| Binomial P(X=x) | C(n,x)·pˣ·(1−p)ⁿ⁻ˣ |
| Binomial Mean | μ = np |
| Binomial Variance | σ² = np(1−p) |
| Poisson P(X=x) | e⁻ᵘμˣ/x! |
| Z-score (normal) | z = (x−μ)/σ |
| Inverse Z | x = μ + z·σ |
| se(X̄) | σ/√n |
| Z for X̄ | z = (x̄−μ)/(σ/√n) |
| se(P̂) | √[p(1−p)/n] |
| CI for μ (σ known) | x̄ ± z_{α/2}·(σ/√n) |
| CI for μ (σ unknown) | x̄ ± t_{α/2,df}·(s/√n), df=n−1 |
| CI for p | p̂ ± z_{α/2}·√[p̂(1−p̂)/n] |
| t-test statistic | t_{df} = (x̄−μ₀)/(s/√n) |
| z-test for proportion | z = (p̂−p₀)/√[p₀(1−p₀)/n] |
| Matched-pairs | t = (d̄−d₀)/(s_D/√n), df=n−1 |

**Critical z-values:**
- 90% CI: 1.645; 95% CI: 1.96; 99% CI: 2.576

## Unit 5 Formulas

| Formula | Equation |
|---------|----------|
| Regression equation | ŷ = b₀ + b₁x |
| Residual | e = y − ŷ |
| OLS objective | Minimize SSE = Σe² = Σ(y−ŷ)² |
| Slope | b₁ = s_xy / s²_x |
| Intercept | b₀ = ȳ − b₁x̄ |

---

# EXAM QUICK-REFERENCE CARD {#exam-quick-reference-card}

## "If the exam asks me to..." → Use this:

| Task | Approach |
|------|----------|
| Find P(not A) | Complement: 1 − P(A) |
| Find P(A or B) | Addition rule: P(A)+P(B)−P(A∩B) |
| Find P(A given B) | P(A∩B)/P(B) |
| Find P(A and B) | P(A\|B)·P(B) |
| Update probability with new info | Bayes' Theorem |
| Find expected value of discrete RV | Σxᵢ·P(X=xᵢ) |
| Count successes in n trials | Binomial distribution |
| Count events over time/space | Poisson distribution |
| Find probability for normal dist | Z-score → table/software |
| Find x given probability | Inverse Z: x = μ + z·σ |
| Estimate mean from sample | CI for μ (use z if σ known, t if unknown) |
| Estimate proportion from sample | CI for p |
| Test a claim about population mean | Hypothesis test (4-step procedure) |
| Compare two independent groups | Two-sample t-test |
| Compare before vs. after | Matched-pairs t-test |
| Predict y from x | Regression equation ŷ = b₀ + b₁x |
| Interpret slope | "1-unit increase in x → b₁ change in ŷ" |
| Compare regression models | Use Adjusted R² (not R²) |
| Spot outlier (numerical) | Z-score > 3 or < −3 |
| Spot outlier (visual) | Boxplot IQR method: beyond Q1−1.5IQR or Q3+1.5IQR |

## Key Decision Points:

**CI for mean: z or t?**
- σ known → use **z**
- σ unknown → use **t** with df = n−1

**Normal approximation valid for proportion?**
- Need: np ≥ 5 AND n(1−p) ≥ 5

**CLT applies (use normal for X̄)?**
- Population normal → always
- Population non-normal → need **n ≥ 30**

**Two-sample or matched-pairs?**
- Samples independent → Two-sample test
- Samples are paired (before/after, same subject) → Matched-pairs

**R² vs. Adjusted R²?**
- Compare models with SAME number of predictors → R²
- Compare models with DIFFERENT number of predictors → **Always use Adjusted R²**

## Common α Critical Values:

| Confidence | α | z_{α/2} | Use t when... |
|-----------|---|---------|--------------|
| 90% | 0.10 | 1.645 | σ unknown |
| 95% | 0.05 | 1.96 | σ unknown |
| 99% | 0.01 | 2.576 | σ unknown |

## Reject or Not?

```
p-value < α  →  REJECT H₀  →  Evidence supports H_A
p-value ≥ α  →  FAIL to reject H₀  →  Not enough evidence
```

---
*Study companion created for CMP-SC 4350/7350 Exam 1 | Units 1–5*
*Prof. Abdelnasser Ouda | University of Missouri*
