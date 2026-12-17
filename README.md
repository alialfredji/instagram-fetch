# instagram-fetch

A small Node.js module that fetches public data for an Instagram profile or post.

- For Node.js scripts that need basic profile or post data without the official API.
- It loads the public Instagram page and reads the data embedded in it.
- It also works out a few extra numbers, like average likes and engagement rate.

Status: old, not maintained. Written in 2019 and not published on npm. Instagram has changed its pages since then, so it likely no longer works.

## Quick start

Install from GitHub:

```bash
npm install github:alialfredji/instagram-fetch
```

Then load it. The functions are exported from `src`:

```js
const instagramFetch = require('instagram-fetch/src')
```

## Usage

Both functions return a promise.

Get a profile by username:

```js
const profile = await instagramFetch.getProfile('instagram')
console.log(profile)
```

Get a post by its code (the part after `/p/` in the post URL):

```js
const post = await instagramFetch.getPost('Bq0gUSGgFv7')
console.log(post)
```

## Docs

- [Profile data model](pages/profile-data-model.md): every field `getProfile` returns.
- [Post data model](pages/post-data-model.md): every field `getPost` returns.
