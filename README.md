# EventHub-Api

RESTful Backend API for the **EventHub** Event Management & Ticketing Platform, built with **Node.js**, **Express**, **TypeScript**, and **Prisma ORM**.

- **Live API**: [event-hub-api-seven.vercel.app](https://event-hub-api-seven.vercel.app)
- **Frontend Repository**: [EventHub](https://github.com/AmrEmirate/EventHub)

## Key Features
- **Authentication**: JWT authentication and Google OAuth 2.0 via Passport.js.
- **Event & Ticketing Engine**: Event CRUD, ticket tier management, transaction processing, and rate limiting.
- **Media Storage**: Cloudinary integration for event banners and assets.
- **Testing**: Automated test suite using **Jest**.

## Tech Stack
- **Backend**: Node.js, Express, TypeScript
- **Database**: Prisma ORM, PostgreSQL
- **Auth & Media**: Passport Google OAuth2, Cloudinary, `express-rate-limit`
