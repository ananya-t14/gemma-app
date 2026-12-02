# Gemma — Frontend

A collaborative jewellery catalogue and ownership-tracking prototype exploring blockchain-backed product records.

## Implementation
- Next.js Pages Router, React, JavaScript, Material UI, Emotion and Tailwind CSS.
- Category and product browsing, search, product details, login and registration interfaces.
- Product sale status controls, product and transaction console, wallet-related UI.
- Axios service connecting to the [companion API](https://github.com/ananya-t14/gemma-backend); ethers and a contract ABI support blockchain-related interactions.

## Local development
Use a Node.js version compatible with the historical Next.js 13 dependencies.

```sh
npm install
npm run dev
```

Open http://localhost:3000. Review the API configuration and use a separate test environment before exercising connected workflows. Build with `npm run build`.

## Status
Historical team prototype, not a production commerce platform. Deployment, contract execution and end-to-end tests have not been revalidated. Individual contribution boundaries should be confirmed before attributing specific components.
