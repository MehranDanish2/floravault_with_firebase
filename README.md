# 🌿 FloraVault

A community plant database in a single web page. Browse and search plants, add new species with images, and identify a plant from a photo with AI.

## Features

- Search and filter plants by category (flower, tree, herb, shrub, grass) and type (medicinal, edible, ornamental, poisonous)
- Add a species: common and scientific name, habitat, description, benefits, risks, tags and images
- Entries are stored in **Firebase Firestore**, so everyone sees the same database
- AI plant identifier: upload a photo to get a suggested identification
- Light and dark mode

## Run it

Open `index.html` in a browser, or serve the folder (for example with the VS Code Live Server extension).

The Firebase config is in `index.html`. To use your own database, create a Firebase project and replace the config.

> The AI identifier calls the Anthropic API from the browser without a key, so it only works inside environments that supply one. To run it elsewhere, route the request through a small backend that holds your API key.

## Built with

HTML · CSS · JavaScript · Firebase Firestore · Anthropic Claude API
