# Nyzuri Browser plugins

The official plugin marketplace of [Nyzuri Browser](https://github.com/uqlock/browser).
Browsers that carry its key list it as "Official" without being added.

A plugin marketplace: `index.json` lists the plugins, whose packages are attached to this repository's releases (one release per version, tagged `<id>-<version>`), and
`index.json.sig` is its signature by the marketplace's key.

To add it in the browser (Settings, Plugins, Marketplaces), enter:

- the address `https://raw.githubusercontent.com/uqlock/registry/HEAD/`;
- the key fingerprint `ZTBU-TPCC-L37L-BJUP-SSIR`
  (in full: `ZTBU-TPCC-L37L-BJUP-SSIR-52QU-YQAS-AVJX-73QZ-NBFT-Y4SD-5NQ7-SYKA`).

Every plugin is signed by its publisher, and the browser shows what it asks for
before installing it.

Maintainers: `marketmaker add` lists a signed package, `marketmaker sign`
signs the index again (at least every 180 days, or it expires), and
`marketmaker check` checks a checkout (`--remote <url>` downloads every listed
package as the browser does).
