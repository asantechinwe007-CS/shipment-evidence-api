\# Shipment Evidence API



A small TypeScript API developed as part of a cocoa shipment traceability application.



\## What it does



This project provides two main functions:



1.File Upload:Receives uploaded files and saves them in the application's uploads directory.

2\. Evidence Management Saves evidence details in PostgreSQL and retrieves previously saved evidence records.



Technologies



\- TypeScript

\- Next.js API Routes

\- PostgreSQL

\- Node.js



Project Structure



&#x20;

shipment-evidence-api/

├── evidence/

│   └── route.ts

├── lib/

│   └── db.ts

├── upload/

│   └── route.ts

└── README.md



Database Configuration





The database connection uses the `DATABASE\_URL` environment variable.



I Never commit database passwords, API keys, or other secrets to GitHub.



Learning Objectives



This project demonstrates working with HTTP POST and GET requests, file uploads, PostgreSQL queries, and backend API development.

It is part of my project CocoaPass . With my understanding and help of AI i was able to build a cocoa traceability platform also learnt alot during this process.

