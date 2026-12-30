# 🍪 Cookie Order Automation with n8n & AI

## Overview

An intelligent cookie-order management automation built with **n8n, Google Gemini, JavaScript, and Google Sheets**.

The system allows customers to submit orders using natural language instead of filling in multiple fields. AI extracts the order information, validates it, and automates order processing and daily baking preparation.

The goal is to reduce manual work, minimize order errors, and simplify bakery operations.

## ✨ Key Features

- **AI-Powered Order Extraction:** Uses Google Gemini to understand customer messages in English and French.
- **Structured Data Extraction:** Automatically identifies:
  - Customer name
  - Cookie flavours
  - Quantities
  - Pickup date
- **Order Validation:** Checks required information, supported flavours, positive quantities, and valid pickup dates.
- **Customer Correction Loop:** If an order is invalid, the customer receives an explanation of the errors and can submit a corrected message.
- **Order Approval:** Valid orders are presented for approval before being saved.
- **Google Sheets Integration:** Automatically stores approved orders.
- **Automated Baking Summary:** Calculates the total quantity of each cookie flavour required for the following day.
- **The order processing workflow** 
- <img width="1647" height="636" alt="image" src="https://github.com/user-attachments/assets/5fcf4a47-26f6-4245-b70e-7ce6e58c384e" />
- **The baking summary workflow**
- <img width="1211" height="463" alt="image" src="https://github.com/user-attachments/assets/c9a9e405-28b8-4e58-8e34-c7f188a13c5b" />





## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | Natural-language understanding and information extraction |
| JavaScript | Data validation, transformation, and calculations |
| Google Sheets | Order storage and baking summaries |

## 🔄 Automation Workflows

### 1. AI-Powered Order Processing

**Workflow:** `Order Processing`

1. Customer submits an order through an n8n form.
2. Google Gemini analyzes the message and extracts structured order information.
3. A JavaScript validation node checks the extracted data.
4. If the order is invalid, the customer receives the validation errors through a correction form and can submit a corrected message.
5. The corrected message is processed and validated again.
6. If valid, the order is sent for approval.
7. Approved orders are automatically saved to Google Sheets, with one row per cookie flavour.

### 2. Daily Baking Summary

**Workflow:** `Daily Baking Summary`

1. A Schedule Trigger runs automatically every day at 18:00.
2. The workflow retrieves approved orders from Google Sheets.
3. JavaScript filters orders scheduled for the following day.
4. Quantities are grouped by cookie flavour.
5. The resulting baking summary is appended to a separate Google Sheets tab.

## 🧪 Example: Customer Order

**Customer message:**

> Hi, I'm Nadia. I want to order 5 chocolate cookies, 6 pistachio cookies, and 10 Lotus cookies. Pickup date: 2027-01-02.

**AI-extracted output:**

```json
{
  "customer": "Nadia",
  "items": [
    {
      "flavour": "chocolate",
      "quantity": 5
    },
    {
      "flavour": "pistachio",
      "quantity": 6
    },
    {
      "flavour": "lotus",
      "quantity": 10
    }
  ],
  "pickup_date": "2027-01-02",
  "issues": []
}
```

**Expected result:** After validation and approval, three order rows are stored in Google Sheets.

## 🔁 Example: Invalid Order & Customer Correction

**Original customer message:**

> Hi, I'm Nadia. I want 5 chocolate cookies, 6 pistachio cookies and 10 Lotus cookies.

**Validation result:**

The order is rejected because the pickup date is missing.

**Customer feedback:**

```text
We couldn't process your order for the following reasons:

- Pickup date missing.

Please correct your message and submit it again.
```

**Corrected customer message:**

> Hi, I'm Nadia. I want 5 chocolate cookies, 6 pistachio cookies and 10 Lotus cookies. Pickup date: 2027-01-02.

The corrected message is sent through the AI extraction and validation process again. If all conditions are satisfied, the order proceeds to approval.

## 📊 Google Sheets Structure

The project uses two Google Sheets tabs.

### 1. Orders Sheet

| order_id | customer | flavour | quantity | pickup_date | status |
|---|---|---|---|---|---|
| ORD-001 | Nadia | chocolate | 5 | 2027-01-02 | approved |
| ORD-001 | Nadia | pistachio | 6 | 2027-01-02 | approved |
| ORD-001 | Nadia | lotus | 10 | 2027-01-02 | approved |

Each flavour is stored as a separate row, while all rows belonging to the same order share an order ID.

### 2. Baking Summary Sheet

| pickup_date | flavour | total |
|---|---|---|
| 2027-01-02 | chocolate | 5 |
| 2027-01-02 | pistachio | 6 |
| 2027-01-02 | lotus | 10 |

The baking summary helps identify the total production requirements for each flavour.

## 🚀 Setup & Installation

### Prerequisites

- An n8n instance (local or cloud).
- A Google Gemini API key.
- A Google account with Google Sheets access.

### Installation

1. Clone this repository:

```bash
git clone https://github.com/Nadiaayari/n8n-order-automation.git
```

2. Open your n8n instance.
3. Import the workflow JSON files from the `workflows/` directory.
4. Configure your Google Gemini credentials.
5. Connect your Google Sheets account.
6. Select your spreadsheet and configure the required tabs:
   - `orders`
   - `baking`
7. Test the workflows with sample orders.
8. Activate the workflows.

**Note:** API keys and credentials must be configured directly in n8n. Never commit private credentials to GitHub.

## 📁 Project Structure

```text
n8n-order-automation/
│
├── workflows/
│   ├── order-processing.json
│   └── daily-baking-summary.json
│
├
│
├── README.md
```

## 🎯 Project Goals

- Automate repetitive order-management tasks.
- Use LLMs to transform unstructured customer messages into structured data.
- Improve data quality through validation and customer feedback.
- Automate daily production planning.
- Demonstrate practical applications of AI and workflow automation in small businesses.

## 👩‍💻 Author

**Nadia Ayari**  
Data Science Engineering Student | AI & Automation Enthusiast

[GitHub Profile](https://github.com/Nadiaayari)
