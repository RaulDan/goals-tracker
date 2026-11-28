# sv

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Module Federation mode

```sh
npm ci
npm run serve:federation
```

Start `npm run start:mock-server` separately for the API on 7001. Stop the
standalone Vite server first: both modes use port 5000. The remote entry is
`http://localhost:5000/remoteEntry.js`, container `goals_tracker`, exposing
`./mount` to Angular host 4201 and React host 3001.

`npm run build:federation` emits `dist/federation`; publish the entry and all
chunks together with CORS allowing the host origins. The dedicated client-only
Webpack/Svelte build reuses the existing page while retaining SvelteKit's
standalone commands. Svelte's injected component CSS stays in each mount's
Shadow DOM. The asynchronous disposer unmounts the instance and removes its DOM.

The page listens for the `goals:changed` browser event while mounted and
reloads goals from the API. The book app sends this event after creating a
completed goal through the API. If the goals page is not mounted, it loads the
goal the next time it opens. The mock API holds goals in memory only.
The host-provided event bus also notifies the page after the to-do app creates
a goal. It subscribes only while mounted and reloads the goals from the same API.

Set `VITE_GOALS_API_URL` in the build process environment to change the API URL
(default `http://localhost:7001`). For PowerShell:
`$env:VITE_GOALS_API_URL = 'https://example.com'; npm run build:federation`.
Federation configuration reads process environment, not Vite's `.env` loader.
The book app currently posts Read goals to `http://localhost:7001`, so its API
URL must also be updated if the goals app uses a different backend.
Set the to-do app's `REACT_APP_GOALS_API_URL` to this same API URL.

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```sh
# create a new project
npx sv create my-app
```

To recreate this project with the same configuration:

```sh
# recreate this project
npx sv@1.1.1 create --template minimal --types ts --add prettier --install npm goals-tracker
```

## Adding features

Add features to your project with `sv add`:

```sh
npx sv add
```

For example, to add Tailwind CSS:

```sh
npx sv add tailwindcss
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

The Svelte app runs on [http://localhost:5000](http://localhost:5000).

### Mock backend

Run the goals mock backend:

```sh
npm run start:mock-server
```

It runs on [http://localhost:7001](http://localhost:7001), loads default data from
`static-mock-server/mock-data/goals.json` at startup, and exposes:

- `GET /goals`
- `GET /goals/:id`
- `POST /goals`
- `PUT /goals/:id`
- `PATCH /goals/:id`

### Run frontend + backend together

```sh
npm run start-all-sv
```

## Building

To create a production version of your app:

```sh
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.
