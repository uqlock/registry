# Nyzuri Browser plugins

The official plugin marketplace of [Nyzuri Browser](https://github.com/uqlock/browser).
Browsers that carry its key list it as "Official" without being added.

A plugin marketplace: `index.json` lists the plugins, whose packages are attached to this repository's releases (one release per version, tagged `<id>-<version>`), and
`index.json.sig` is its signature by the marketplace's key. `media.json`, signed in
`media.json.sig` by the same key, pins each plugin's cover and screenshots, attached to
the same release as its package; browsers that do not know it never read it, and the
index does not change for it.

To add it in the browser (Settings, Plugins, Marketplaces), enter:

- the address `https://raw.githubusercontent.com/uqlock/registry/HEAD/`;
- the key fingerprint `ZTBU-TPCC-L37L-BJUP-SSIR`
  (in full: `ZTBU-TPCC-L37L-BJUP-SSIR-52QU-YQAS-AVJX-73QZ-NBFT-Y4SD-5NQ7-SYKA`).

Every plugin is signed by its publisher, and the browser shows what it asks for
before installing it.

## Publishing a plugin

Anyone can submit a plugin by pull request: see [CONTRIBUTING.md](CONTRIBUTING.md).
`publishers/<fingerprint>.toml` names a publisher's key and the GitHub accounts that
may submit for it; `plugins/<id>.toml` names the signed package to list, which its
publisher hosts, and its SHA-256. Neither lists anything by itself: only `index.json`,
signed by the marketplace's key, does.

CI checks each pull request (`.github/workflows/submission.yml`) and labels it
(`.github/workflows/label.yml`) for review. It cannot tell whether a plugin
misbehaves: review, and the capabilities the browser grants only with the user's
consent, are the defences.

## Maintainers

`marketmaker` (uqlock/marketmaker) keeps the index. `marketmaker add` lists a signed
package, `marketmaker sign` signs the index again (at least every 180 days, or it
expires), and `marketmaker check` checks a checkout (`--remote <url>` downloads every
listed package as the browser does). The marketplace's key never leaves a
maintainer's machine; no workflow holds it.

Reviewing a submission: one maintainer approves every pull request. The labels say
what else it needs:

- `sensitive`: read the source at the tagged commit, rebuild the package and compare
  the module's digest; both maintainers approve;
- `capabilities-added`, `new-host`: confirm the reason the description gives;
- `high-grade`: check the plugin needs those capabilities;
- `new-publisher`, `publisher-changed`: confirm who the publisher is and that the
  GitHub accounts belong to it. A public key proves nothing about who copied it into a
  file: confirm that the package's address and `source` are in repositories owned by an
  account the file lists, or ask the publisher to confirm from a channel already known.
  A new publisher file for a key that already signs listed plugins is refused by the
  check; add those files yourself;
- `changes-outside-data`: the pull request changes files besides `plugins/` and
  `publishers/`, possibly the check itself, whose result then means nothing. A
  submission never does; close it or ask for a clean one.

The check is advice: a pull request runs the check workflow as the pull request has it.
After merging a submission, list it from a clean, up-to-date `main`, which checks
everything again on your machine before the key is used:

```sh
tools/list-plugin org.example.hello --key market.key
git push
```

`tools/list-plugin` runs `marketmaker submission fetch` (downloads and checks, no
key), asks for confirmation, runs `marketmaker add` (signs, no network), attaches the
package and its images to the release `<id>-<version>` with `gh release create`, and
commits `index.json`, `media.json` and their signatures. Look at the cover and
screenshots in `upload/<id>-<version>/` before confirming: they appear on the
website as they are.

To change the cover and screenshots of a listed version without a new version:

```sh
tools/set-media org.example.hello listing/listing.toml --key market.key
git push
```

It runs `marketmaker media set` (checks the images and signs `media.json`, no
network; the index does not change), attaches the images to the version's release with
`gh release upload --clobber`, and commits `media.json` and its signature. Push after the release exists, or browsers fail to
install the new version until it does.

Repository settings this process relies on: a required approving review for pull
requests to `main`, with maintainers allowed to push the listing commits of
`tools/list-plugin` (and other index changes) to `main` directly; approval required
before workflows run for pull requests from forks (Settings, Actions, General); and the
labels above created once. "Submission" is not a required check: it fails, by design,
on any pull request that is not a submission, such as a maintainer's change to this
README or to a workflow.
