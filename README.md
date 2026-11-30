# Cambridge Frontend (Angular)

## Requirements
- Node.js and npm
- Angular CLI (optional; project uses its local CLI after installation)

## Run locally
Open a terminal in this folder and run:

```bash
npm install
npm start
```

Then open http://localhost:4200

## Production build
```bash
npm run build
```

## Project structure
- `src/app/components`: shared Navbar and Footer
- `src/app/pages`: Home, Training Centers, Trainers, Not Found
- `src/app/models`: TypeScript interfaces
- `src/app/data`: fictional mock data
- `src/app/app.routes.ts`: Angular routes

The project uses standalone Angular components, Angular Router, template control flow (`@for`, `@if`), two-way search binding, and CSS only. No backend, database, authentication, services, admin dashboard, or UI framework is included.
