<div align="center">

<img src="localloot/assets/images/logo.png" alt="LocalLoot logo" width="140" />

# LocalLoot

**Loot smart, not blind.**<br />
An Android marketplace for used phones, with an AI Deal Report that helps buyers judge a listing before they pay.

<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Gemini_AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini AI" />

</div>

## ✨ Highlights

- 📱 Sellers post used phones with 3 to 6 photos
- 🔍 Buyers search, filter and save listings, then call or WhatsApp the seller
- 🤖 The AI Deal Report checks photos against the listing and flags what cannot be verified
- ⚖️ Prices and verdicts come from fixed rules, not from the AI

```mermaid
flowchart LR
    A[Listing and photos] --> B[Gemini observations]
    A --> C[Price estimate]
    B --> D[Verdict rules]
    C --> D
    D --> E[AI Deal Report]
```

## 📚 Documentation

- [Full project README](localloot/README.md): features, setup and how to run it
- [Test results](localloot/docs/TEST_RESULTS.md)
- [Backend and setup](localloot/functions/README.md)

> **Note:** this version runs locally with Firebase emulators, and its price data is sample data for testing.

## 👥 Team

Final semester Mobile Computing project, Air University, Islamabad.

| Member | Module |
| --- | --- |
| Nouman Ahmed (group leader) | App setup, authentication, AI analysis, Deal Report |
| Meerab Fatima | Seller listings, photos, AI image analysis |
| Muhammad Hassan Shahid | Marketplace, search and filters, price comparison |
| Syed Saim Abbas | Firebase data support, integration, testing |
