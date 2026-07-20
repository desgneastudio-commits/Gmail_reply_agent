# 📋 Customer Feedback Automation using n8n

## 📖 Overview

This project is an **n8n automation workflow** that collects customer feedback through an n8n form, determines whether a customer should receive a discount based on their feedback, and stores all responses in a Google Sheet.

The workflow automates the complete feedback collection process without requiring any manual intervention.

---

## 🚀 Features

- Collect customer details through an n8n form
- Capture:
  - Email ID
  - Name
  - Age
  - Feedback
- Categorize feedback as:
  - Positive
  - Neutral
  - Negative
- Automatically decide whether the customer receives a discount
- Store all responses in Google Sheets
- No coding required after deployment

---

## 🛠 Workflow

```
Form Submission
       │
       ▼
Check Feedback Type
       │
 ┌─────┴─────┐
 │           │
Positive   Neutral/Negative
 │           │
 ▼           ▼
Discount   No Discount
 │           │
 └─────┬─────┘
       ▼
Append Data to Google Sheets
```

---

## 📄 Form Fields

| Field | Type | Required |
|--------|------|----------|
| Email ID | Email | ✅ |
| Name | Text | ✅ |
| Age | Number | ✅ |
| Feedback | Dropdown | ✅ |

Feedback options:

- Positive
- Neutral
- Negative

---

## ⚙️ Workflow Logic

### Step 1
Customer submits the feedback form.

### Step 2
The workflow checks the selected feedback.

- If feedback = **Positive**
  - Give_discount = **Yes**

- Otherwise
  - Give_discount = **No**

### Step 3
The workflow appends the following data to Google Sheets:

- Email
- Name
- Age
- Feedback
- Give_discount

---

## 📊 Google Sheet Output

| Email | Name | Age | Feedback | Give_discount |
|--------|------|-----|----------|---------------|
| abc@gmail.com | John | 24 | Positive | Yes |
| xyz@gmail.com | Alice | 31 | Neutral | No |

---

## 🧰 Technologies Used

- n8n
- Google Sheets
- Google Sheets OAuth2
- n8n Form Trigger

---

## 📂 Workflow Nodes

1. Form Trigger
2. IF Node
3. Discount Yes (Set Node)
4. Discount No (Set Node)
5. Google Sheets (Append Row)

---

## 🔄 Workflow Flow

```
Form Trigger
      │
      ▼
     IF
   ┌───────┐
   │       │
Positive  Others
   │       │
   ▼       ▼
Set Yes  Set No
    │      │
    └──┬───┘
       ▼
Google Sheets
```

---

## 📌 Prerequisites

Before using this workflow, ensure you have:

- n8n installed
- Google account
- Google Sheets OAuth2 credentials configured
- A Google Sheet with the following columns:

```
Email
name
age
feedback
Give_discount
```

---

## 🎯 Future Improvements

- Send thank-you emails automatically
- Generate discount coupon codes
- Send notifications to Slack or Discord
- Perform sentiment analysis using AI
- Store responses in a database
- Create analytics dashboards

---
