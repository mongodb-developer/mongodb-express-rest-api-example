# MongoDB and Express.js REST API sample application

This repository contains the sample application for the [MongoDB and Express.js REST API tutorial](https://www.mongodb.com/languages/express-mongodb-rest-api-tutorial).

## How To Run

1. You can follow the [Getting Started with Atlas](https://docs.atlas.mongodb.com/getting-started/) guide, to learn how to create a free Atlas account, create your first cluster and get your Connection String to the database.
    * [Use a free Atlas account](https://www.mongodb.com/cloud/atlas/register) (recommended if you plan to keep your work)
        * Register for a free MongoDB Atlas account
        * Create a new database cluster
        * Obtain the connection string
    * Try it now (no account required) with an Ephemeral Atlas Cluster
        * Run one command that creates an [Atlas Ephemeral Cluster](https://www.mongodb.com/docs/atlas/tutorial/create-ephemeral-cluster/#create-the-ephemeral-cluster) to get a free cluster and connection string. It lasts 48 hours. Claim it by registering within 7 days to keep it.

    Then, set the Atlas URI connection parameter in `server/.env` to your Connection String:
```
ATLAS_URI=mongodb+srv://<username>:<password>@sandbox.jadwj.mongodb.net/myFirstDatabase?retryWrites=true&w=majority
```

2. Start the Express server:
```
cd server
npm install
npm run dev
```

3. Start the React app (in a new terminal window):
```
cd app
npm install
npm start
```

## Disclaimer

Use at your own risk; not a supported MongoDB product
