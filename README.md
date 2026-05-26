# SONiC Foundation Landscape

🌄 Landscape for exploring members, software, and hardware in the SONiC
Foundation ecosystem.

This repository contains the data files and images required to generate the
SONiC Foundation landscape. The software that generates it can be found at the
[`cncf/landscape2`](https://github.com/cncf/landscape2) repository. Please see
its README file for more information about how it works.

The deployed site lives at <https://sonic.landscape2.io>.

## Adding a new entry

The requirements for adding new entries are as follows:

- Projects must be open source and hosted on or mirrored to GitHub.
- For organizations: only SONiC Foundation members appear in the *Members*
  group (per the SONiC Board working group directive — see the
  [SONiC Landscape Proposal](https://etherpad.lfnetworking.org/p/SONiC_Landscape_Proposal)).
- Hardware, software, and product/solution entries are accepted for member
  organizations. Open questions about scope (e.g. SAI-compatible non-members,
  Products & Solutions criteria) are tracked in the proposal etherpad.
- Each entry needs a logo. The logo file must be an SVG with the company,
  product, or project name in English embedded in the artwork.

## Members data

Member data in this repository (under the `SONiC Members` category in
`landscape.yml`) is built nightly using the
[LFX Landscape Tools](https://github.com/jmertic/lf-landscape-tools).
Any changes made directly to member entries will be overwritten. For member
entries, those changes can be made in the LFX Organization Dashboard. If you
cannot access those resources, please create a helpdesk ticket to request the
changes.