# theSiegs.github.io

Static pages served by GitHub Pages at <https://thesiegs.github.io/>. Today there is one page,
used by the Glint Android app. There is nothing to install here.

**Status:** active, rarely changes.

## Pages

| Path | What it is |
|---|---|
| [`/glint/`](https://thesiegs.github.io/glint/) | Glint's Home Assistant sign-in client page. |

The site root has no page (it returns 404).

### `/glint/`: Home Assistant sign-in

Glint signs in to Home Assistant with OAuth. Home Assistant identifies an app by a URL (its
IndieAuth `client_id`), and Glint's is `https://thesiegs.github.io/glint/`. During sign-in Home
Assistant fetches this page and returns to the app only if the app's address is listed in one
of its `<link rel="redirect_uri">` tags:

- `com.thesiegs.glint://auth-callback` (Glint).

Other app builds can sign in only once their callback is added here.

The page itself only explains this to someone who opens it. Nothing is sent to or stored on
GitHub; signing in happens on your own Home Assistant.

Rules for editing it:

- It must stay at exactly `/glint/` (the app's `client_id`).
- Keep the `<link>` tags in the first 10 kB of the file; Home Assistant reads no further.
- `.nojekyll` makes GitHub serve the files as they are.

## Related

- Glint releases: <https://github.com/theSiegs/glint-releases>
