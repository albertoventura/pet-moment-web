# PetMoment

Angular web app to browse random dog and cat photos and keep your favorites.

**Live demo:** https://albertoventura.dev/petmoment/

## Features

- Toggle between dogs and cats, with images loaded from [The Dog API](https://thedogapi.com/) and [The Cat API](https://thecatapi.com/)
- Save and remove favorites, persisted in the browser's local storage
- Copy an image to the clipboard

## Stack

Angular 13, Angular Material, RxJS and TypeScript.

## Structure

Feature modules (`features/explore`, `features/favs`), with `core/` (services, models, toolbar) and `shared/` (card and dialog components).

## Running locally

1. Get free API keys at The Dog API and The Cat API.
2. Create `petmoment-frontend/key/key.ts` (ignored by git):

   ```ts
   export const key = { dog_key: 'YOUR_DOG_API_KEY', cat_key: 'YOUR_CAT_API_KEY' };
   ```

3. Install and run (Node.js 16, the version supported by Angular 13):

   ```bash
   cd petmoment-frontend
   npm install
   npm start
   ```
