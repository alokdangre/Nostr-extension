# X Like Extension Competency Test

This folder contains a very small browser extension for the competency test.

Its job is intentionally simple:

- run across X pages
- find tweet cards that have a real `status/<id>` URL
- inject a Nostr Like action directly into the tweet action bar
- sign and publish a real Nostr external-content reaction for the tweet URL

## Why this version is small

The competency prompt asks for a **statically injected** Like button.
That means the first version should prove you understand:

- browser extension structure
- DOM selection
- page injection
- dynamic-page handling on X

This version goes one step further and wires the click to a real Nostr reaction flow.

## Files

- `manifest.json`: tells the browser what the extension is and where it should run
- `content.js`: the script that runs inside matching X pages
- `page-bridge.js`: a page-context bridge used to talk to `window.nostr`
- `verified-directory.json`: a local stand-in for the future verified handle directory
- `styles.css`: the button styling

## How it works step by step

### Step 1: Match the correct page

The extension now runs on:

- `https://x.com/*`
- `https://twitter.com/*`

This is configured in `manifest.json`, and the script still only injects into tweet cards that have a real status URL.

### Step 2: Wait for X to finish rendering

X is a single-page app, so content appears and changes after the initial page load.
Because of that, `content.js` uses a `MutationObserver` to keep watching the page.

### Step 3: Detect tweet cards

The script looks for:

- `article[data-testid="tweet"]`

For each article, it finds a link containing `/status/` and extracts:

- author handle
- status id
- canonical tweet URL

### Step 4: Find the action bar

Inside the tweet article, the script looks for:

- `div[role="group"]`

That is usually the row containing reply, repost, like, and other action buttons.

### Step 5: Inject our own button

Before injecting, the script checks whether the tweet author's X handle appears in `verified-directory.json` and is marked verified.

Only then does it create a new action item and append it inside the action bar so it visually blends with X's UI.
It also adds a marker attribute so we do not inject duplicates for the same tweet.

### Step 6: Bridge into the page signer

Browser extensions run content scripts in an isolated world.
Because of that, the content script cannot directly rely on page globals like `window.nostr`.

So we inject `page-bridge.js`, which runs in the page context and can call:

- `window.nostr.getPublicKey()`
- `window.nostr.signEvent()`

### Step 7: Query current reaction state

As tweet cards are injected, the content script asks relays for the current user's latest reaction for that tweet URL.

This fixes the refresh problem: if you already liked a tweet earlier, the button can come back in the liked state after reload.

To make that reload experience more reliable, the extension also keeps:

- your last known public key in local storage
- the last known like/unlike state for each `(pubkey, tweet URL)` pair

Then it reconciles that cached state with relays.

That tells us whether the next click should:

- publish `+` as a like
- or publish `-` as an unlike

### Step 8: Create and publish the Nostr reaction

The extension uses the same event shape as the main repo:

- `kind: 17`
- `content: "+"` for like or `"-"` for unlike
- `tags: [["k", "web"], ["i", canonical_tweet_url]]`

In the real project, this click will:

- resolve the author handle to a verified pubkey
- decide whether the button should be shown at all
- later attach zap behavior for verified authors

## Important product note

This prototype now follows the real product rule more closely:

- it only shows the button for authors listed in `verified-directory.json`

That file is a temporary local stand-in for the real verified mapping source.

In the actual project, the linked issue says the extension should show the button only when the tweet author has an X handle and `npub` mapping that is connected and verified in `nostr.directory`.

## How to load it in Chrome

1. Open `chrome://extensions`
2. Turn on `Developer mode`
3. Click `Load unpacked`
4. Select this folder: `competency-test/x-like-extension`
5. Open X and scroll through a feed or open tweets from handles currently listed in `verified-directory.json`

Current sample handles:

- `@callebtc`
- `@martybent`
- `@fiatjaf`

## What to look for when testing

- the button appears in tweet action bars
- it appears only for handles present in `verified-directory.json`
- only one button is injected
- refreshing the page still works
- moving to another tweet via X navigation still works
- clicking prompts your Nostr signer
- after success, the icon changes to the liked state
- clicking again should publish the unlike form (`-`)

## What comes next after this

After the static version works, the next upgrade is:

1. add verified handle-to-pubkey resolution
2. only render the action for verified authors
3. add zap support
4. optionally query and show public reaction counts
