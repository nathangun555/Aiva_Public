# AiVA for Business

An iOS application built with Swift and SwiftUI. AiVA provides order management, invoicing, widget and notification tracking, all with a share-extension features with Firebase integration, an AI Assistant embed in the app to even further assist business owners, and a SwiftUI-first architecture.

Disclaimer: This project is just a snapshot of the ongoing development. Newer updates and features, bug fixes, etc. will not be displayed here.
---

## Project Overview

AIVA is an AI-powered business assistant built for solopreneurs and small online businesses. It automates the entire order workflow—from parsing messy WhatsApp messages into structured orders, to generating invoices, tracking production and delivery, and surfacing real-time business insights through an interactive chatbot.
​
The project includes:

- A SwiftUI iOS app for managing orders, calendar, Kanban board, and notifications.
​- Supabase backend (Postgres, Edge Functions) for authentication, data storage, AI integration, and analytics.
​- OpenAI gpt-4-o-mini for most of the foundational AI model, as An AI layer that parses free-form text, keeps short-term conversation context, and exposes business metrics (revenue, best-selling products, top customers) via natural‑language chat.
​
## Features

- Order list, order cards and order forms
- Invoice generation and PDF preview (uses `PDFKitView`) 
- Calendar and date-range utilities
- Photo & video attachments and upload support
- Custom UI components built in SwiftUI (CustomTabBar, DraggableFormSection, etc.)
- Widget support via `MakroWidgetExtension`
- Share extension for quick content sharing
- Basic analytics and settings (Firebase-backed)

## Tech Stack

- Swift
- SwiftUI
- WidgetKit & App Intents
- Firebase (client SDK via `GoogleService-Info.plist`)
- PDFKit
- AVFoundation (for video/photo handling)

## Requirements

- iOS 14.0+ (Widgets require iOS 14+; the app may target a more recent baseline — verify in project settings)
- Swift 5.6+ (match Xcode toolchain)

## Installation

1. Clone the repository:

   git clone <repo-url>

2. Open the project in Xcode:

- If you use CocoaPods or a workspace, open `MakroApple_Team2.xcodeproj` or the `.xcworkspace` if present. Otherwise open the `.xcodeproj`.

3. Add Firebase configuration (if not included):

- Place your `GoogleService-Info.plist` in the project root or in the app target resources and ensure it is added to the main app target.

4. Configure Signing & Capabilities:

- Set your Team, provisioning profiles, and entitlements for the main app and both extensions (`MakroWidgetExtension`, `ShareExtension`).

5. Build & Run on a device or simulator from Xcode.

## Project Structure

- `MakroApple_Team2/` — main app target
  - `AppDelegate.swift`, `MakroApple_Team2App.swift`, `ContentView.swift` — app entry points
  - `Components/` — reusable SwiftUI components and UI elements
  - `Helper/` — utility helpers (date formatting, PDFKit view, keyboard helper)
  - `Model/` — data models (Order, Invoice, Menu, etc.)
  - `View/` — feature screens (ChatbotView, AnalyticTabView, Order views)
  - `ViewModel/` — view models and business logic

- `MakroWidgetExtension/` — widget target and related assets
- `ShareExtension/` — share extension target
- `MakroApple_Team2.xcodeproj/` and workspace files
- `MakroApple_Team2Tests/` — unit tests

## Screenshots

![App Screenshot - placeholder](docs/screenshots/app-placeholder.png)
![Widget Screenshot - placeholder](docs/screenshots/widget-placeholder.png)

## Roadmap

- Improve automated tests (unit + UI)
- CI pipeline (GitHub Actions or similar): build, tests, lint
- Git history cleanup for any sensitive files (if needed)
- Add localization support
- Add server-side API integration and secure secret management
- Support for MacOS
