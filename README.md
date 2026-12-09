# byzantine-site

The Byzantine website: **one page, and nothing else, ever.**

Served by GitHub Pages at `https://www.byzantinefault.art/`. The source of the page lives in the
private `gazoy/byzantine` repository, under `website/`; this repository holds only the built
result, so that the page has an origin of its own.

## Why nothing else may be added here

The page remembers a mint that has been sent to a wallet but not yet mined, in a single
`localStorage` key. Browser storage is shared by every page of an origin, and **any page of this
origin can delete that key** — no code in the page can prevent it. If it is deleted, a visitor can
return to a blank slate and an available Mint button while their first mint is still pending, and
pay twice.

That residual is recorded in `SECURITY.md` in the main repository as the reason a dedicated
hostname is a condition of launch and not a nicety. It holds only as long as this origin serves
this page alone.

So: do not add another page, another path, an analytics endpoint, a redirect target, a status page
or a second project to this repository, and do not point another hostname at it. A new site gets a
new repository.

## Publishing a new version of the page

In the main repository, build the release with the contract's address, the price in wei and this
exact canonical address:

```
python3 website/source/build.py --release website/release.html <contract address> <price in wei> https://www.byzantinefault.art/
python3 website/source/build.py --check website/release.html
```

The second command must report that both hashes match the policy before anything is published.
Then copy `website/release.html` here as `index.html`, leaving `CNAME` and this README in place,
and push. Nothing is minified, rewritten or post-processed: the bytes that are checked are the
bytes that are served, because the page's content-security policy pins the hash of its own script
and style, and a browser refuses the page if a single byte differs.

## Settings this repository depends on

- **Public.** GitHub Pages does not publish from a private repository on a free plan.
- **Pages**: deploy from a branch, `main`, folder `/` (root).
- **Custom domain**: `www.byzantinefault.art` (the `CNAME` file in this repository).
- **Enforce HTTPS**: on. The page's canonical address is `https://`, and its frame check compares
  against it.
- DNS at name.com: `CNAME` record on host `www` answering `gazoy.github.io`, and the apex
  `byzantinefault.art` forwarded to `https://www.byzantinefault.art`. The apex must not serve the
  page itself: two live hostnames are two origins with two separate storage areas, and a visitor
  could then see a pending mint on one and a clean slate on the other.
