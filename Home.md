# LaluZ Garage Wiki

LaluZ Garage is workshop management software for a vehicle service centre. It tracks customers, vehicles, job cards, parts and services, billing, photos and WhatsApp messages to customers. Two clients share one Firebase project: a **React web app** and a **native Android app** (Kotlin, Jetpack Compose). A **Flutter port** of the Android app is being written in `flutter/`, mainly as a way to learn Flutter. The web and Android apps stay as they are.

There is no app server. Clients talk to Firestore and Cloud Storage directly, and the **Firestore and Storage security rules are the only security boundary**. A few Cloud Functions do work that clients must not do themselves.

## Start here

| If you want to… | Read |
| :--- | :--- |
| See how the pieces fit together | [Architecture Overview](Architecture-Overview) |
| Set up Flutter and the tools | [Getting Started](Getting-Started) |
| Learn how the Flutter port will be built | [Flutter Migration Plan](Flutter-Migration-Plan) |
| Understand the data | [Data Model](Data-Model), [Firestore Repositories](Firestore-Repositories) |
| Understand who can do what | [Auth, Roles and App Gates](Auth-Roles-and-App-Gates), [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules) |

## What the workshop does with it

```mermaid
flowchart LR
    A[Customer arrives] --> B[Intake: vehicle, customer, photos]
    B --> C[Job card: pending]
    C --> D[In progress: parts, labour, tasks]
    D --> E[Completed]
    E --> F[Bill printed or sent on WhatsApp]
    F --> G[Delivered]
    A -.->|no vehicle on file| W[Walk-in: sale or repair]
```

## All pages

**Foundations**
- [Architecture Overview](Architecture-Overview)
- [Getting Started](Getting-Started)
- [Flutter Migration Plan](Flutter-Migration-Plan)

**Data and backend**
- [Data Model](Data-Model): collections, fields, statuses
- [Firestore Repositories](Firestore-Repositories): reads, writes, increments, offline saves
- [Auth, Roles and App Gates](Auth-Roles-and-App-Gates): sign-in, roles, PINs, gate order
- [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules)
- [Photo Pipeline](Photo-Pipeline): compression, upload queue, cleanup
- [Sync, Updates and Preferences](Sync-Updates-and-Preferences)

**Features**
- [Dashboard](Dashboard)
- [Intake](Intake): checking in a vehicle
- [Services and Job Cards](Services-and-Job-Cards)
- [Billing and Bills](Billing-and-Bills)
- [WhatsApp Messages](WhatsApp-Messages)
- [Walk-ins](Walk-ins)
- [Inventory](Inventory): parts and services
- [Vehicles](Vehicles)
- [Camera and Photo Viewer](Camera-and-Photo-Viewer)
- [Job Lists](Job-Lists): technician queues (Android only)

**Settings and admin**
- [Settings](Settings)
- [Team Management](Team-Management)
- [Statistics](Statistics)
- [Activity Log](Activity-Log)
- [App Updates](App-Updates)
- [Maintenance and Databases](Maintenance-and-Databases)

**UI**
- [App Shell and Navigation](App-Shell-and-Navigation)
- [Design System](Design-System)
- [Components](Components)
- [Sign-in and Gate Screens](Sign-in-and-Gate-Screens)
- [Motion and Transitions](Motion-and-Transitions)

## Where this wiki comes from

These pages were written from a reading of the Android source (`compose-app/`), `firestore.rules`, `storage.rules` and `functions/`. Five detailed porting specs sit beside the wiki in `flutter/analysis/`. When the code and this wiki disagree, the code is right; please fix the page.
