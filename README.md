# Backend Automation

An interactive Node.js CLI tool that scaffolds a modular Express.js + Mongoose (MongoDB) backend project with optional JWT/Argon2 authorization, request validation, Multer file uploads, and CORS/environment configuration.

## Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended) and `npm`
- [MongoDB](https://www.mongodb.com/) connection string for the generated `.env`

## Installation

```bash
git clone <repository-url>
cd script
npm install
```

## Usage

Run the CLI inside the target directory where you want to scaffold your new backend project:

```bash
node path/to/script.js
```

On Windows, you can also use the included batch wrapper:

```bat
tebo.bat
```

### Interactive Prompts

1. **Authorization (`y/n`)** — Installs `jsonwebtoken` and `argon2`, enables `credentials: true` in CORS, and generates `middlewares/authorizationMiddlewares.js`.
2. **Validation folder (`y/n`)** — Creates a `validations/` directory with per-model `<model>Validations.js` stubs using `express-validator`.
3. **Number of models (`0+`)** — Prompts for each model name (`model1` … `modelN`) and generates matching models, controllers, routes, middlewares, and optional validations, plus mounts them in `index.js`.

## Generated Folder Structure

```text
<target-project>/
├── controllers/
│   └── <model>Controllers.js
├── middlewares/
│   ├── <model>Middlewares.js
│   └── authorizationMiddlewares.js   # when authorization = y
├── models/
│   └── <model>.js
├── routes/
│   └── <model>Routes.js
├── uploads/
├── utilities/
│   ├── configurations/
│   │   ├── DBConfigurations.js
│   │   └── multerConfigurations.js
│   └── responseMessages.js
├── validations/                      # when validation = y
│   └── <model>Validations.js
├── .env
├── .gitignore
├── index.js
├── package.json
└── package-lock.json
```

## License

This project is licensed under the [MIT License](LICENSE).
