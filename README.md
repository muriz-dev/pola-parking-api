# Pola Parking API

A RESTful API for managing parking operations built with TypeScript and Drizzle ORM.

## Features

- Modern TypeScript implementation
- Database management with Drizzle ORM
- OpenAPI/Swagger documentation
- RESTful API design

## Prerequisites

- Node.js (v18 or higher recommended)
- npm or pnpm
- Database (PostgreSQL/MySQL/SQLite - based on your Drizzle configuration)

## Installation

1. Clone the repository
```bash
git clone https://github.com/muriz-dev/pola-parking-api.git
cd pola-parking-api
```

2. Install dependencies
```bash
npm install
# or
pnpm install
```

3. Set up environment variables
```bash
cp .env.example .env
```
Edit the `.env` file with your database credentials and other configuration.

4. Run database migrations
```bash
npm run db:migrate
# or
pnpm db:migrate
```

## Usage

Start the development server:
```bash
npm run dev
# or
pnpm dev
```

## API Documentation

API documentation is available via OpenAPI specification. Check the `openapi.json` file for detailed endpoint information.

## Project Structure

```
pola-parking-api/
├── drizzle/          # Database migrations
├── src/              # Source code
├── openapi.json      # API documentation
├── drizzle.config.ts # Drizzle ORM configuration
└── package.json      # Project dependencies
```

## Technologies

- **TypeScript** - Type-safe JavaScript
- **Drizzle ORM** - Lightweight TypeScript ORM
- **OpenAPI** - API documentation standard

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**muriz-dev**

## Contributing

Contributions, issues, and feature requests are welcome!
