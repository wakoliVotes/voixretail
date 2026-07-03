# VoixRetail

> **Speak your sales. Let AI do the rest.**

VoixRetail is an AI-powered Android application that converts spoken sales into structured business records. Instead of manually entering transactions or scanning barcodes, salespeople simply describe each sale, and the application automatically extracts product information, pricing, discounts, and timestamps.

Designed with an offline-first architecture, VoixRetail simplifies sales recording for small and medium-sized retailers while providing intelligent daily reports and business insights.

---

## Features

- 🎙️ Voice-based sales recording
- 🤖 AI-powered transaction extraction
- 📦 Inventory management
- 💰 Automatic price and discount detection
- 📊 Daily sales summaries
- 📈 Business analytics
- 🔍 Transaction search
- 📄 Report generation
- 📱 Modern Material 3 interface
- ⚡ Offline-first architecture

---

## Example

### Voice Input

> Sold two exercise books at five hundred each with fifty shillings discount.

### Generated Transaction

| Field | Value |
|-------|-------|
| Date | Today |
| Time | Current Time |
| Product | Exercise Book |
| Quantity | 2 |
| Unit Price | 500 |
| Discount | 50 |
| Total | 950 |

---

## Tech Stack

### Frontend

- Kotlin
- Jetpack Compose
- Material 3

### Architecture

- MVVM
- Clean Architecture
- Repository Pattern

### Storage

- Room Database
- DataStore

### Dependency Injection

- Hilt

### AI

- Speech Recognition
- Natural Language Processing
- Large Language Models (LLMs)

---

## Project Structure

```
app
├── core
├── data
├── domain
├── feature
└── navigation
```

---

## Roadmap

### Phase 1

- Authentication
- Inventory
- Voice recording
- Local database
- Sales recording

### Phase 2

- AI transaction extraction
- Product matching
- Reports
- Analytics

### Phase 3

- Cloud sync
- Multi-device support
- AI assistant
- Business insights

### Phase 4

- Multi-branch support
- Accounting integration
- API platform
- Enterprise features

---

## Why VoixRetail?

Traditional POS systems require typing, scanners, and constant interaction. VoixRetail allows retailers to simply speak each sale, reducing manual work while maintaining accurate digital records.

---

## Vision

To make voice the fastest and most natural way for retailers to record sales and gain meaningful business insights through artificial intelligence.

---

## License

This project is licensed under the MIT License.
