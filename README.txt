<div align="center">

# 🧠 SMART PRODUCT REVIEW PLATFORM

### 🚀 AI-Powered Review Analysis & Dynamic Product Ranking System

<p>
  <b>Analyze Customer Reviews • Understand Sentiment • Rank Products</b>
</p>

<br>

<img src="https://img.shields.io/badge/Java-17%2B-orange?style=for-the-badge&logo=openjdk">
<img src="https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?style=for-the-badge&logo=springboot">
<img src="https://img.shields.io/badge/React.js-18%2B-blue?style=for-the-badge&logo=react">
<img src="https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql">
<img src="https://img.shields.io/badge/NLP-Sentiment%20Analysis-purple?style=for-the-badge">

<br><br>

</div>

---

# 📌 ABOUT THE PROJECT

<h2>🧠 Smart Product Review Platform</h2>

<p>
<b>Smart Product Review Platform</b> is a full-stack web application that analyzes customer reviews using <b>Natural Language Processing (NLP)</b> and dynamically updates product scores based on customer feedback.
</p>

The system allows users to:

- 🛍️ Browse products
- 🔎 Search products
- 💰 View product prices
- 🖼️ View product images
- ✍️ Submit reviews
- 🧠 Analyze customer sentiment
- ⭐ Dynamically update product scores
- 📊 View sentiment analytics

---

# 🎯 PROJECT OBJECTIVE

The main objective of this project is to evaluate products using **actual customer review text** rather than depending only on traditional numerical ratings.

```text
                  CUSTOMER REVIEW
                         │
                         ▼
                🧠 NLP ANALYSIS
                         │
                         ▼
              SENTIMENT CLASSIFICATION
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
      POSITIVE        NEUTRAL        NEGATIVE
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                 ⭐ PRODUCT SCORE
                         │
                         ▼
                  🏆 PRODUCT RANK
```

---

# ✨ KEY FEATURES

## 📦 1. Product Management

- 🛍️ View available products
- 🖼️ Product images
- 💰 Product pricing
- 🔗 Direct Buy Now links
- ⭐ Dynamic product score
- 📋 Product details

---

## 🔍 2. Product Search

- 🔎 Real-time product search
- 📝 Search by product name
- ⚡ Fast filtering
- 📱 Responsive interface

---

## ✍️ 3. Review Management

Users can submit reviews for individual products.

### Features

- ✍️ Add customer reviews
- 📖 View product reviews
- 🔄 Review updates
- 🗂️ Review history
- 🧠 Automatic sentiment analysis

---

# 🧠 NLP SENTIMENT ANALYSIS

The platform classifies customer reviews into **five sentiment categories**.

<div align="center">

| 😊 Sentiment | 📊 Meaning |
|:---:|:---|
| 🟢 **Very Positive** | Extremely positive feedback |
| 🟢 **Positive** | Positive feedback |
| ⚪ **Neutral** | Neither positive nor negative |
| 🔴 **Negative** | Negative feedback |
| 🔴 **Very Negative** | Extremely negative feedback |

</div>

---

# 🔤 RULE-BASED SENTIMENT ANALYSIS

The application uses predefined sentiment keywords to analyze customer reviews.

### Example

```text
excellent  → +5
amazing    → +5
good       → +2
nice       → +2
average    →  0
bad        → -2
poor       → -3
terrible   → -5
worst      → -5
```

The detected keywords contribute to the overall review sentiment score.

---

# 📚 LEXICON-BASED SCORING

A Java `HashMap` is used as a sentiment dictionary.

```text
                  REVIEW TEXT
                      │
                      ▼
                Split into Words
                      │
                      ▼
              Search Sentiment Map
                      │
                      ▼
             Calculate Word Scores
                      │
                      ▼
               Total Score
                      │
                      ▼
            Sentiment Classification
```

---

# 🔄 NEGATION HANDLING

The system handles common negation phrases.

### Examples

```text
❌ not good
❌ don't like
❌ didn't like
```

The analyzer considers the effect of the negation instead of simply treating the following word independently.

### Example

```text
"This product is not good"
```

The word **"not"** changes the meaning of **"good"**.

---

# ⚡ CONTRAST ANALYSIS

The system handles contrast words such as:

```text
but
however
```

### Example

```text
"Amazing product but terrible battery"
```

The analyzer gives greater importance to the second clause.

```text
Amazing Product
       +
Terrible Battery
       ↓
Greater importance to second clause
```

---

# ⭐ DYNAMIC PRODUCT RANKING

Product scores are automatically updated based on customer feedback.

<div align="center">

### 🟢 POSITIVE REVIEW

```text
Positive Review
      ↓
Score Increases
      ↓
Product Ranking ↑
```

### 🔴 NEGATIVE REVIEW

```text
Negative Review
      ↓
Score Decreases
      ↓
Product Ranking ↓
```

</div>

This helps identify products that perform well according to **actual customer opinions**.

---

# 📊 ANALYTICS DASHBOARD

The platform provides an analytics dashboard for understanding customer sentiment.

### Dashboard Includes

- 📊 Pie Chart
- 🟢 Positive Reviews
- ⚪ Neutral Reviews
- 🔴 Negative Reviews
- 📈 Sentiment Distribution
- 📋 Review Statistics
- 📊 Interactive Results

---

# 🛠️ TECHNOLOGY STACK

## 🎨 FRONTEND

| Technology | Purpose |
|:---:|---|
| ⚛️ **React.js** | User Interface |
| 🔗 **Axios** | API Communication |
| 📊 **Chart.js** | Data Visualization |
| 🎨 **CSS3** | Styling & Responsive Design |

---

## ⚙️ BACKEND

| Technology | Purpose |
|:---:|---|
| ☕ **Java** | Backend Programming |
| 🌱 **Spring Boot** | Backend Framework |
| 🔌 **REST APIs** | Client-Server Communication |

---

## 🗄️ DATABASE

| Technology | Purpose |
|:---:|---|
| 🐬 **MySQL** | Data Storage |
| 🔗 **JDBC** | Database Connectivity |

---

## 🧠 NLP

| Technology / Technique | Purpose |
|:---:|---|
| 🧠 Rule-Based Analysis | Sentiment Classification |
| 📚 Lexicon-Based Scoring | Sentiment Scoring |
| 🗺️ HashMap | Sentiment Dictionary |
| 🔄 Negation Handling | Context Analysis |
| ⚡ Contrast Analysis | Sentence-Level Analysis |

---

# 🏗️ SYSTEM ARCHITECTURE

```text
                         👤 USER
                           │
                           ▼
                 ┌───────────────────┐
                 │   ⚛️ REACT UI     │
                 └─────────┬─────────┘
                           │
                           │ Axios
                           ▼
                 ┌───────────────────┐
                 │ 🌱 SPRING BOOT    │
                 │    REST APIs      │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │     DAO LAYER     │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │  🐬 MYSQL DB      │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │  🧠 NLP ANALYZER  │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │ ⭐ SCORE ENGINE   │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │ 🏆 PRODUCT RANK   │
                 └───────────────────┘
```

---

# 📂 PROJECT MODULES

## 1️⃣ PRODUCT MODULE

Responsible for product-related operations.

### Functions

```text
✔ Product Listing
✔ Product Details
✔ Product Search
✔ Product Score
✔ Product Ranking
```

---

## 2️⃣ REVIEW MODULE

Responsible for customer reviews.

### Functions

```text
✔ Add Review
✔ Retrieve Reviews
✔ Review History
✔ Sentiment Classification
```

---

## 3️⃣ NLP MODULE

Responsible for processing customer review text.

### Functions

```text
✔ Sentiment Extraction
✔ Keyword Detection
✔ Score Calculation
✔ Negation Handling
✔ Contrast Analysis
```

---

## 4️⃣ RANKING MODULE

Responsible for dynamically updating product scores.

### Functions

```text
✔ Calculate Sentiment Score
✔ Update Product Score
✔ Rank Products
✔ Identify Top Products
```

---

## 5️⃣ ANALYTICS MODULE

Responsible for displaying review statistics.

### Functions

```text
✔ Sentiment Visualization
✔ Review Statistics
✔ Pie Charts
✔ Interactive Analytics
```

---

# 🧮 ALGORITHMS USED

## 🧠 1. Rule-Based Sentiment Analysis

```text
Review
  ↓
Text Processing
  ↓
Keyword Detection
  ↓
Sentiment Rules
  ↓
Classification
```

---

## 📚 2. Lexicon-Based Scoring

```text
Review Text
     ↓
Extract Words
     ↓
Compare with Sentiment Dictionary
     ↓
Assign Scores
     ↓
Calculate Total
     ↓
Determine Sentiment
```

---

## 🔄 3. Negation Handling

Detects:

```text
not
don't
didn't
```

and modifies sentiment interpretation accordingly.

---

## ⚡ 4. Contrast Analysis

Detects:

```text
but
however
```

and gives greater importance to the second clause.

---

## 🔎 5. Linear Search

Used for product filtering and search.

```text
Search Input
     ↓
Compare Product Names
     ↓
Find Matching Products
     ↓
Display Results
```

---

# 🗄️ DATABASE DESIGN

## 📦 PRODUCTS TABLE

| Column | Type |
|:---:|:---:|
| `id` | INT |
| `name` | VARCHAR |
| `description` | TEXT |
| `price` | DOUBLE |
| `image_url` | VARCHAR |
| `buy_link` | VARCHAR |
| `score` | INT |

---

## ✍️ REVIEWS TABLE

| Column | Type |
|:---:|:---:|
| `id` | INT |
| `product_id` | INT |
| `review_text` | TEXT |
| `sentiment` | VARCHAR |

---

# 🔌 REST API DOCUMENTATION

## 📦 GET PRODUCTS

```http
GET /api/products
```

### Description

Returns all available products.

---

## ✍️ ADD REVIEW

```http
POST /api/add-review
```

### Parameters

```text
productId
reviewText
```

### Description

Adds a customer review and performs sentiment analysis.

---

## 📖 GET REVIEWS

```http
GET /api/reviews?productId=1
```

### Description

Returns all reviews associated with a product.

---

## 🧪 TEST API

```http
GET /api/test
```

### Description

Checks whether the backend API is running.

---

# ⚙️ INSTALLATION & SETUP

## 📋 REQUIREMENTS

Install the following:

```text
☕ Java 17+
📦 Maven
🟢 Node.js
📦 npm
🐬 MySQL
```

---

# 📥 CLONE PROJECT

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
```

```bash
cd REVIEW-ANALYTICS-AND-RANKING-DASHBOARD-SYSTEM
```

---

# 🗄️ DATABASE SETUP

### Step 1

Start MySQL.

### Step 2

Create the required database.

### Step 3

Execute the SQL scripts provided in the project.

### Step 4

Configure your database connection.

Example:

```text
Host     : localhost
Port     : 3306
Database : your_database
```

---

# ⚙️ BACKEND SETUP

Run:

```bash
mvn clean install
```

Start Spring Boot:

```bash
mvn spring-boot:run
```

### Backend URL

```text
http://localhost:8080
```

---

# 🎨 FRONTEND SETUP

Navigate to frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start application:

```bash
npm run dev
```

### Frontend URL

```text
http://localhost:5173
```

---

# 🔗 APPLICATION FLOW

```text
                       👤 USER
                         │
                         ▼
                  🛍️ Browse Products
                         │
                         ▼
                  🔍 Search Product
                         │
                         ▼
                   📦 Select Product
                         │
                         ▼
                    ✍️ Write Review
                         │
                         ▼
                   📤 Submit Review
                         │
                         ▼
                 🌱 Spring Boot API
                         │
                         ▼
                   🧠 NLP Analyzer
                         │
                         ▼
               📊 Sentiment Detection
                         │
                         ▼
                 ⭐ Calculate Score
                         │
                         ▼
                🏆 Update Product Rank
                         │
                         ▼
                  📊 Analytics
```

---

# 📁 PROJECT STRUCTURE

```text
REVIEW-ANALYTICS-AND-RANKING-DASHBOARD-SYSTEM/
│
├── 📁 frontend/
│   ├── 📁 public/
│   ├── 📁 src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── index.css
│   │   └── assets/
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── 📁 src/
│   └── main/
│       └── java/
│           └── com/
│               └── review/
│                   ├── controller/
│                   ├── dao/
│                   ├── db/
│                   ├── main/
│                   ├── nlp/
│                   └── service/
│
├── 📄 pom.xml
├── 📄 README.md
├── 📄 LICENSE
├── 📄 LICENSE.txt
├── 📄 .gitignore
└── 📄 Main.java
```

> ⚠️ **Note:** `target/` and generated `.jar` files are excluded from GitHub using `.gitignore`.

---

# 🚀 FUTURE ENHANCEMENTS

## 🤖 Machine Learning

Replace the current rule-based analyzer with a machine-learning-based sentiment model.

## 🔐 Authentication

```text
User Registration
Login
JWT Authentication
Authorization
Role-Based Access
```

## 🎯 Product Recommendations

Recommend products based on:

```text
User Preferences
Review Sentiment
Product Score
Purchase History
```

## 🛡️ Review Moderation

Detect:

```text
Spam Reviews
Fake Reviews
Duplicate Reviews
Inappropriate Reviews
```

## 👨‍💼 Admin Dashboard

Add:

```text
Product Management
Review Management
User Management
Analytics
Ranking Management
```

## ☁️ Cloud Deployment

Deploy the complete application to cloud infrastructure.

---

# 📈 PROJECT HIGHLIGHTS

<div align="center">

| 🚀 Feature | ✅ Status |
|:---:|:---:|
| 🛍️ Product Management | ✅ |
| 🔍 Product Search | ✅ |
| ✍️ Review Management | ✅ |
| 🧠 NLP Sentiment Analysis | ✅ |
| ⭐ Dynamic Product Ranking | ✅ |
| 📊 Analytics Dashboard | ✅ |
| 🔌 REST APIs | ✅ |
| 🗄️ MySQL Database | ✅ |
| 📱 Responsive UI | ✅ |

</div>

---

# 🎓 PROJECT PURPOSE

This project was developed as an **academic/educational full-stack project** to demonstrate the integration of:

```text
        ☕ JAVA
           +
    🌱 SPRING BOOT
           +
      ⚛️ REACT.JS
           +
       🐬 MYSQL
           +
       🔗 JDBC
           +
        🧠 NLP
           +
    ⭐ PRODUCT RANKING
```

---

# 👨‍💻 AUTHOR

<div align="center">

## KUMBAM SAI KIRAN

### 🎓 B.Tech — Computer Science Engineering

</div>

---

# 📜 LICENSE

This project is developed for **educational and academic purposes**.

---

<div align="center">

# ⭐ SMART PRODUCT REVIEW PLATFORM

### 🧠 Analyze Reviews  
### 📊 Understand Sentiment  
### ⭐ Rank Products

<br>

**Built with ❤️ using Java • Spring Boot • React.js • MySQL • NLP**

</div>

---
