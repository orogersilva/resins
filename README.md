# Places I'd send you to eat

- `index.html` - the landing page
- `data/profiles.json` - the list of Instagram profiles, in carousel order
- `privacy.html` - what loads from Instagram, and how to turn it off
- `images/` - the browser tab icon and the picture for shared links
- `.pages.yml` - the admin form for Pages CMS

## The list
Each profile needs only its username. The colour is optional.

    [
      { "username": "restaurant_one", "color": "#1f6f8b" },
      { "username": "restaurant_two" }
    ]

- `username`: without @ and without a link
- `color`: the main colour of the profile photo. The background gradient is built from it. Without it, the page uses a standard blue.

The list starts with Instagram's own account so you can test the page. Replace it with your restaurants.

## Try it on your computer
Run `python3 -m http.server` in this folder and open http://localhost:8000
Opening `index.html` by double-clicking will not load the list.

## Put it online
1. Create a GitHub repository and upload everything in this folder, including the hidden file `.pages.yml`.
2. In the repository, open Settings, then Pages, and publish from the main branch. Netlify, Vercel and Cloudflare Pages also work.
3. Go to https://app.pagescms.org, sign in with GitHub and choose the repository. Open "Instagram profiles" to edit the list.
4. If the site moves to another address, such as a custom domain, update `og:image` in `index.html`. It must be a full https:// address, or shared links have no picture.

## Change the page name
Replace "Places I'd send you to eat" in `index.html` (the `<title>`, the `og:title` and the `<h1>`) and in `privacy.html` (the `<title>` and the link back).
