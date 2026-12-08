# Publishing a plugin in the official marketplace

Anyone can submit a plugin. You build and sign it with your own publisher key, host the
signed package yourself, and open a pull request here that names it. CI checks the
pull request; a maintainer reviews it, merges it and lists the plugin. Browsers then
download the package from this repository's releases and check your signature before
installing it.

One plugin per pull request. A pull request changes only `plugins/<id>.toml` and, the
first time, `publishers/<fingerprint>.toml`; anything else is refused.

## What you need

- [devkit](https://github.com/uqlock/devkit), the plugin authors' tool.
- A place to host the signed package over HTTPS, such as a release of your plugin's
  own GitHub repository.
- A public source repository for the plugin. Reviewers read it.

## 1. Make a publisher key (once)

```sh
devkit key new publisher.key      # asks for a passphrase
devkit key show publisher.key
```

`key show` prints three lines:

```
public key:  <64 hex digits>
fingerprint: ABCD-EFGH-IJKL-MNOP-QRST
full:        ABCD-EFGH-IJKL-MNOP-QRST-...
```

Keep the key file and its passphrase safe and private. Every version of your plugins
must be signed with this key (or one it hands over to, see "Changing your key"); a
lost key means your plugins can only be published again as new plugins.

## 2. Build, pack and sign the package

```sh
devkit new hello --id org.example.hello --template js-widget   # or wasm-rust
npm --prefix hello install --save-dev @uqlock/widgets         # js-widget only
devkit build hello
devkit check hello/dist
devkit pack hello/dist                                         # org.example.hello-0.1.0.nlplugin
devkit sign --key publisher.key org.example.hello-0.1.0.nlplugin
sha256sum org.example.hello-0.1.0.nlplugin
```

Before packing, set `publisher.name` in `plugin.json` to your publisher name (step 4),
exactly: the check compares them. The plugin's `id` is yours for good once it is
listed: choose a reverse-DNS name you control (`org.example.hello`,
`io.github.<user>.hello`).

## 3. Host the package

Upload the signed `.nlplugin` file somewhere it is served over HTTPS, for example:

```sh
gh release create v0.1.0 org.example.hello-0.1.0.nlplugin    # in your plugin's repository
```

Its address is then
`https://github.com/<you>/<repo>/releases/download/v0.1.0/org.example.hello-0.1.0.nlplugin`.
Leave it there until your plugin is listed: a maintainer downloads it from there and
attaches the same file to a release of this repository, from which browsers install it.
The file must stay byte for byte what you signed; a different file is refused.

## 4. Open a pull request

Fork this repository and add, the first time, your publisher file, named after your
key's fingerprint (the `fingerprint:` line of `devkit key show`):

`publishers/ABCD-EFGH-IJKL-MNOP-QRST.toml`

```toml
name = "Example Org"               # your publisher name, as in plugin.json
key = "<the public key line of devkit key show>"
github = ["your-github-user"]      # the GitHub accounts that may submit for this key
```

and the plugin file, named after the plugin's id:

`plugins/org.example.hello.toml`

```toml
id = "org.example.hello"
publisher = "ABCD-EFGH-IJKL-MNOP-QRST"       # your publisher file's fingerprint
source = "https://github.com/<you>/<repo>"   # the plugin's source code

[package]
version = "0.1.0"
url = "https://github.com/<you>/<repo>/releases/download/v0.1.0/org.example.hello-0.1.0.nlplugin"
sha256 = "<the digest sha256sum printed>"
```

### A cover and screenshots (optional)

The marketplace's pages show a cover for each plugin, and screenshots on its page.
Without a cover, the pages draw one from your icon. To show your own, host the images
next to your package and name them in the plugin file:

```toml
[cover]
url = "https://github.com/<you>/<repo>/releases/download/v0.1.0/cover.webp"
sha256 = "<sha256sum of the image>"

[[screenshots]]                     # up to six, in the order they are shown
url = "https://github.com/<you>/<repo>/releases/download/v0.1.0/1.webp"
sha256 = "<sha256sum of the image>"
caption = "The answer appears as you type"   # shown with it, and read out in its place
```

| | Cover | Screenshot |
|---|---|---|
| Format | PNG, JPEG or WebP; no SVG, no animation | the same |
| Size | exactly 16:9, from 960 by 540 to 3840 by 2160 pixels | landscape, from square to 21:9, 640 to 3840 wide, 360 to 2400 high |
| File | at most 1 MiB | at most 2 MiB |

Show the plugin itself: screenshots of the browser with your plugin at work, cropped
if you like. Do not draw interfaces the plugin does not have. The images are part of
the review: a maintainer looks at them before listing the plugin, and signs them with
the listing, so they change only through another pull request.

Open the pull request from an account listed in `github`. In its description, say what
the plugin does and why it needs each capability it asks for.

## 5. What CI checks

The "Submission" check runs `marketmaker submission check` and fails when:

- the pull request changes anything but one plugin file (and its publisher file), or
  removes a file;
- the author is not listed in the publisher file on the base branch (a first pull
  request with a new publisher file is labelled `new-publisher` instead, and a
  maintainer confirms who you are, for example that the package and `source` are in
  repositories your listed account owns);
- the publisher file is new but its key already signs listed plugins (ask a
  maintainer: anyone can copy a public key);
- a file has an unknown field, a wrong name or a malformed value;
- the package cannot be downloaded over HTTPS, is over 16 MiB, or its SHA-256 differs
  from the plugin file's;
- a cover or screenshot cannot be downloaded, differs from its SHA-256, is not a PNG,
  JPEG or WebP whose structure holds together, is animated, or breaks the size rules
  above, or a caption is empty, longer than 140 characters or has control characters;
- the package is not signed by the publisher file's key, or its manifest is invalid or
  gives another id, version or publisher name;
- the id is listed already under another publisher's key, or the version is not newer
  than the listed one;
- your publisher name or plugin name is too close to another publisher's or plugin's.

The check's output (in the run's summary) lists the plugin's capabilities and the
labels the pull request gets:

| Label | Meaning |
|---|---|
| `capabilities-added` | an update asks for a capability the listed version does not; explain why in the description |
| `new-host` | an update adds a `net:<host>`; explain why |
| `high-grade` | the plugin asks for a High or Critical capability; the reviewer checks it needs it |
| `sensitive` | the plugin asks for a Sensitive capability (automation, credentials, programs, D-Bus, screen capture, input); the reviewer reads the source at its tag and rebuilds it, and both maintainers approve |
| `new-publisher` | your publisher file is new |
| `publisher-changed` | your pull request changes your publisher file |
| `changes-outside-data` | the pull request changes files outside `plugins/` and `publishers/` |

CI cannot tell whether a plugin misbehaves. Review, and the capabilities the browser
grants only with the user's consent, are the defences.

## Updates

Build the new version with a higher `version` in `plugin.json`, pack and sign it with
the same key, host it, and open a pull request that changes `[package]` in your plugin
file: `version`, `url` and `sha256`. The cover and screenshots belong to a version:
keep `[cover]` and `[[screenshots]]` in the file (pointing at the same or new images)
to show them with the new version too.

## Changing your key

Hand each plugin over to the new key in the package that is the first signed with it:

```sh
devkit key new new.key
devkit build hello                 # build replaces hello/dist, so rotate after it
devkit key rotate --old publisher.key --new new.key --id org.example.hello --out hello/dist/key-rotation.json
devkit pack hello/dist
devkit sign --key new.key org.example.hello-0.2.0.nlplugin
```

Then add a publisher file for the new key (with the same `name`), and point the plugin
file's `publisher` at it. The check accepts the new key because the listed key handed
the plugin over to it; the new publisher file is labelled `new-publisher`. Keep the old
publisher file until every plugin it lists has moved.

## Adding someone who may submit

Change `github` in your publisher file in a pull request opened by an account already
listed there. It is labelled `publisher-changed`.

## Withdrawing a version

Open an issue. Maintainers remove plugins from the index.
