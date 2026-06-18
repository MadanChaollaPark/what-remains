# What Remains

A self-contained, one-minute interactive world built for **Codex's Day Off**.

**[Play the live experience](https://9-160-72-121.nip.io/what-remains/)**

## Run it

Open `index.html` directly in any modern browser. There is no build step, server, login, API key, or network request.

The experience gives the player sixty heartbeats and six irreversible choices. Each choice spends ten heartbeats, so browser or computer-control latency cannot steal part of the intended experience. The ending is assembled from the consequences of those choices, and the player can leave one sentence in browser storage for the next world to discover.

## Controls

- Mouse, touch, or keyboard
- Optional procedural sound generated in the browser
- The final inscription can be kept as a plain-text file

## Reset the inherited inscription

Clear browser storage for the page, or run this in the browser console:

```js
localStorage.removeItem('what-remains-memory')
```
