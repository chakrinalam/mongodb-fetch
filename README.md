# mongodb-fetch

Small Node.js script that uses digest authentication to call the MongoDB Atlas API and list groups (projects).

**Key files**
- [app.js](app.js): main script using `digest-fetch` to call the Atlas API.
- [package.json](package.json): project manifest and `start` script.

## Requirements
- Node.js 16+ (ES modules + top-level `await` support)
- npm

## Setup
1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file in the project root with your MongoDB Atlas API public and private keys:

```
mpublic=YOUR_PUBLIC_KEY
mprivate=YOUR_PRIVATE_KEY
```

Note: do not commit `.env` or keys to source control.

## Run
Start the script using the included npm script:

```bash
npm start
```

This runs `node --env-file=.env app.js`. The script calls the Atlas API endpoint for groups and prints the JSON response to the console.

## How it works
- `app.js` creates a `DigestFetch` client using `process.env.mpublic` and `process.env.mprivate`.
- It sends a GET request to `https://cloud.mongodb.com/api/atlas/v2/groups` with the `Accept: application/vnd.atlas.2023-11-15+json` header and logs the parsed JSON.

## Customization
- To call other Atlas endpoints, update the URL in `app.js`.
- To change API version, update the `Accept` header.

## Troubleshooting
- If you get authentication errors, verify the keys in `.env` and that the API keys have proper permissions.
- If you see syntax or runtime errors, ensure your Node.js version supports ES modules and top-level `await`.

## Security
- Keep API keys secret. Use environment variables or a secure secrets manager in production.

## License
MIT
