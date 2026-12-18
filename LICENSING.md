# WSILabs licensing

WSILabs software is copyright **Toby C. Cornish**, who grants every license described
here. WSILabs is the project's name.

This page summarizes the licenses. Where it and a license text differ, the license text
governs.

## At a glance

| Repository | License |
|---|---|
| [wsi-annotations](https://github.com/WSILabs/wsi-annotations) | PolyForm Noncommercial 1.0.0 |
| [wsireader](https://github.com/WSILabs/wsireader) (formerly opentile-go) | PolyForm Noncommercial 1.0.0 |
| [wsitools](https://github.com/WSILabs/wsitools) | PolyForm Noncommercial 1.0.0 |
| [wsi-label-tools](https://github.com/WSILabs/wsi-label-tools) | PolyForm Noncommercial 1.0.0 |
| [datamatrix-reader](https://github.com/WSILabs/datamatrix-reader) | Apache 2.0, under review |
| [wsi-fixtures](https://github.com/WSILabs/wsi-fixtures) | MIT for the scripts and documents; each slide under its own license |
| [dicom](https://github.com/WSILabs/dicom) | MIT: a fork of [suyashkumar/dicom](https://github.com/suyashkumar/dicom), under its license |
| [dicom3tools-mirror](https://github.com/WSILabs/dicom3tools-mirror) | BSD: an unchanged mirror of David Clunie's dicom3tools |
| OpenScope, the web viewer and the other private repositories | Proprietary |

## Noncommercial use is free

The [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)
lets anyone use, change and share the software for any noncommercial purpose. That
includes:

- **Personal use** for research, experiment, testing, study, hobby projects and the like,
  with no commercial application in view.
- **Use by noncommercial organizations**, however they are funded: charities, educational
  institutions, public research organizations, public safety or health organizations, and
  government institutions. A university study sponsored by a company qualifies; the
  sponsor needs its own license to put the software into a product.

Whether a hospital or laboratory qualifies depends on the organization using the
software. If you aren't sure, ask (see [Contact](#contact)).

When you share the software, with or without changes, pass on the license (or its URL)
and the `Required Notice:` line from its `LICENSE` file. The license calls these releases
source-available rather than open source: the source is public, and commercial use is
not granted.

## Commercial use needs a license

A commercial license is needed for, for example:

- building the software into a product you sell or distribute, such as a workstation or
  scanner software;
- running it behind a paid or hosted service;
- using it in a company's own processing, including calling the wsitools command line
  from a pipeline;
- shipping a WSILabs executable with a commercial product.

One agreement covers the components and interfaces you use (for example the library, its
C API, and its Python and browser builds) and states where you may deploy and
redistribute them.

## Earlier releases

Versions released before the change keep the license they were released under:

| Repository | Earlier license | Last version under it |
|---|---|---|
| opentile-go (renamed wsireader at v0.68.0) | Apache 2.0 | v0.65.0 |
| wsitools | Apache 2.0 | v0.26.12 |
| wsi-label-tools | MIT | v0.2.0 |
| wsi-annotations | GPL-3.0-or-later | commit `d230e60` (no release was tagged) |

Later versions are under PolyForm Noncommercial 1.0.0.

## The OpenScope desktop app

OpenScope will be free to install and run, including at work in a commercial laboratory.
Its terms ship with its first public release. Bundling, rebranding or building it into
another product needs a commercial license. The app includes Qt and other third-party
components under their own licenses, listed with the app.

## The web viewer and products

The web viewer (wsi-viewer) is proprietary. It runs inside WSILabs products (OpenScope,
Slidebox and the PowerPoint add-in) under each product's terms. Licensing it for use in
other software is possible by agreement.

## Third-party code

Each repository's license covers the repository as a whole. Code from others, and code
derived from it, is used under its own license, whose conditions (such as keeping the
authors' notices and a copy of the license) are met in a `NOTICE` file, a `licenses/` or
`third_party/` directory, or the files themselves. For example, wsireader includes
material derived from opentile (Apache 2.0) and tifffile (BSD 3-Clause).

## Contributions

Because the software is offered under two licenses, code from outside contributors needs
a contributor agreement that lets it be offered under both. Please open an issue before
sending a pull request. Bug reports and feature requests are welcome.

## Contact

For a commercial license, or to ask whether your use is commercial, contact
Toby C. Cornish through [github.com/cornish](https://github.com/cornish).
