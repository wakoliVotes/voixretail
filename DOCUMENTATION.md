# VoixRetail Documentation

**Version:** 1.0.0

---

# Overview

VoixRetail is an AI-powered Android application that transforms spoken sales into structured business records. Instead of manually entering transactions into a POS system or writing them in a sales book, salespeople simply describe each sale using natural speech.

The application automatically extracts relevant transaction details—including items sold, quantity, selling price, discounts, and timestamps—and stores them in a local database. At the end of the day, VoixRetail generates comprehensive sales summaries and reports without requiring additional manual work.

The goal is to make digital sales recording simple, fast, and accessible for small and medium-sized retailers.

---

# Problem Statement

Many small businesses still rely on handwritten sales books, calculators, spreadsheets, or memory to record daily transactions.

Existing Point-of-Sale systems often require:

- Barcode scanners
- Computers
- Manual typing
- Employee training
- Continuous interaction during every sale

These approaches increase transaction time, introduce human error, and discourage digital adoption.

VoixRetail solves this problem by allowing sales to be recorded naturally through voice.

---

# Objectives

## Primary Objectives

- Eliminate manual sales recording
- Convert spoken sales into structured transactions
- Automatically generate daily reports
- Reduce bookkeeping errors
- Save time during customer transactions

## Secondary Objectives

- Improve inventory visibility
- Provide sales analytics
- Support offline operation
- Enable AI-powered business insights

---

# Target Users

VoixRetail is designed for:

- Bookshops
- Stationery stores
- Grocery shops
- Hardware stores
- Pharmacies
- Electronics stores
- Boutique shops
- Mini supermarkets
- Market vendors
- School canteens
- Small retail businesses

---

# Core Features

## Voice Sales Recording

Salespeople simply speak naturally.

Example:

> Sold two exercise books at five hundred each with fifty shillings discount.

The application records:

- Date
- Time
- Product
- Quantity
- Unit Price
- Discount
- Total Amount

---

## AI Transaction Extraction

The AI identifies:

- Product name
- Quantity
- Selling price
- Discount
- Customer (optional)
- Notes

---

## Automatic Date & Time

Every transaction automatically receives:

- Current Date
- Current Time

No manual entry required.

---

## Inventory Matching

If products already exist in inventory, VoixRetail intelligently matches spoken names to stored products.

Example:

Voice:

Counter Book

Database:

A4 Counter Book 192 Pages

The system automatically selects the correct product.

---

## Transaction Confirmation

Before saving, the application displays:

- Product
- Quantity
- Price
- Discount
- Total

The user can:

- Confirm
- Edit
- Cancel

---

## Daily Reports

At the end of each day, VoixRetail automatically generates:

- Total Sales
- Number of Transactions
- Revenue
- Discounts Given
- Best-selling Products
- Sales by Employee

---

# Functional Requirements

- Voice recording
- Speech-to-text conversion
- AI entity extraction
- Local database storage
- Inventory management
- Sales reports
- Offline operation
- Export reports
- Search transactions

---

# Non-Functional Requirements

## Performance

- Speech processing under 3 seconds
- Report generation under 5 seconds
- Fast local database queries

## Reliability

- Offline-first architecture
- Automatic backups
- Crash recovery

## Security

- Local data encryption
- Secure authentication
- Role-based access
- Audit logs

---

# Technology Stack

## Frontend

- Kotlin
- Jetpack Compose
- Material 3

## Architecture

- MVVM
- Clean Architecture
- Repository Pattern

## Dependency Injection

- Hilt

## Local Storage

- Room Database
- DataStore Preferences

## AI

- Speech Recognition API
- Natural Language Processing
- Large Language Model integration

## Backend (Future)

- Ktor
- PostgreSQL
- Firebase

---

# Project Structure

```
app/

├── core/
│   ├── common/
│   ├── database/
│   ├── datastore/
│   ├── network/
│   ├── ui/
│   └── util/
│
├── data/
│   ├── dao/
│   ├── entity/
│   ├── mapper/
│   └── repository/
│
├── domain/
│   ├── model/
│   ├── repository/
│   └── usecase/
│
├── feature/
│   ├── dashboard/
│   ├── inventory/
│   ├── reports/
│   ├── sales/
│   ├── settings/
│   └── voice/
│
└── navigation/
```

---

# Future Enhancements

- Cloud synchronization
- Multi-branch support
- Voice authentication
- AI business assistant
- Receipt generation
- Barcode fallback
- OCR support
- Customer loyalty
- Accounting integration
- AI sales forecasting

---

# Vision

VoixRetail aims to become the easiest way for retailers to record sales by replacing manual data entry with natural conversation. By combining speech recognition, artificial intelligence, and business analytics, the platform empowers businesses to operate more efficiently while maintaining accurate digital records.
