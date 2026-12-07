# Jess

A lightweight HTTP client that lives inside VS Code. Build and send API requests, then save them into collections so you can come back to them later, without leaving your editor.

## Features

- **Send requests from a simple form**: choose `GET`, `POST`, `PUT` or `DELETE`, enter a URL, and hit **Send Request**.
- **Bearer token support**: paste a token and Jess adds an `Authorization: Bearer <token>` header for you.
- **JSON bodies**: write the request body as JSON for `POST`, `PUT` and `DELETE` requests. (`GET` requests are sent without a body.)
- **Response viewer**: see the status code, status text and the JSON response right under the form.
- **Cookie handling**: cookies returned by the server (`Set-Cookie`) are remembered while the request window is open and sent along with your following requests.
- **Saved requests sidebar**: save any request under a name and a collection. Saved requests show up in the **Saved Requests** view in the activity bar, grouped by collection.
- **Reload and manage**: click a saved request to load it back into the form, or delete individual requests and whole collections.
- **Persistent storage**: collections are stored in VS Code's global state, so they are still there after you restart the editor.

## Usage

### Make a request

1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`).
2. Run **Jess: Make new request**.
3. Pick a method, enter the URL, and optionally add a token and a JSON body.
4. Click **Send Request**. The response appears below the form.

### Save a request

1. Fill in the request form as above.
2. Enter a **Name** and a **Collection** in the save form.
3. Click **Save Request**.

If the collection doesn't exist yet it is created for you. Saving a request with a name that already exists in the same collection overwrites it.

### Use saved requests

Open the **Saved Requests** icon in the activity bar. Collections are listed as expandable groups.

- Click a request's name to open it in the request window, ready to edit and send.
- Click **Delete** next to a request to remove it.
- Click **Delete Collection** to remove a collection and everything in it.

## Commands

| Command | Description |
| --- | --- |
| `Jess: Make new request` (`jess.openWindow`) | Opens the request window. |

## Requirements

- VS Code `1.146.0` or newer

## Development

```bash
git clone https://github.com/antimonicacid/jess.git
cd jess
npm install
```

The webview scripts are written in TypeScript and bundled with esbuild, so run the watchers alongside the TypeScript compiler while developing:

```bash
npm run watch            # compile the extension
npm run watch:nr         # bundle the new request webview script
npm run watch:srsidebar  # bundle the saved requests sidebar script
```

Then press `F5` in VS Code to launch an Extension Development Host with Jess loaded.

Other scripts:

```bash
npm run compile  # one-off build
npm run lint     # run ESLint
npm test         # run the extension tests
```

## Project structure

```
src/
  extension.ts             # activation, command and sidebar registration
  NewRequest.ts            # request window (webview panel), sends requests
  SavedRequests.ts         # saved requests sidebar (webview view)
  Request.ts               # HTTP request model
  Collection.ts            # collection model
  SavedCollections.ts      # helpers for (de)serialising collections
  new-requests/            # HTML, CSS and script for the request form
  saved-requests/          # HTML, CSS and script for the sidebar
  render-collections/      # shared message types
media/                     # icons
```

## Known limitations

- Only `GET`, `POST`, `PUT` and `DELETE` are supported.
- Request bodies are sent as JSON (`Content-Type: application/json`) and responses are displayed as JSON.
- Custom headers other than the bearer token are not yet configurable.
