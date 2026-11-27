# Source and attribution

This is a mixed-source personal skills snapshot, not a relicensing of third-party work.

- OpenAI system and curated standalone skills: existing LICENSE.txt/license.txt and NOTICE.txt retained in their folders. The four included system skills have Apache-2.0 license files.
- Vercel snapshot: upstream https://github.com/vercel/vercel-plugin ; imported version 0.21.0 / local cache b767f8fa, as recorded by its original README. Upstream Apache-2.0 notice is in licenses/vercel--vercel-plugin-LICENSE.txt; the complete Apache-2.0 text is in licenses/Apache-2.0.txt. This snapshot omits application/connector registration files.
- Firecrawl: source associations from the local installer lock are preserved in provenance.json. Sources are https://github.com/firecrawl/cli , https://github.com/firecrawl/skills , and https://github.com/firecrawl/firecrawl-workflows . ISC texts for the latter two repositories are in licenses/. The CLI repository license endpoint returned 404; no license is invented or substituted for those files.
- Planning with Files: https://github.com/OthmanAdi/planning-with-files ; MIT text retained in licenses/.
- UI/UX Pro Max: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (updated to v2.15.0 / commit 11ca2b3); MIT text retained in licenses/nextlevelbuilder--ui-ux-pro-max-skill-LICENSE.txt.
- Other standalone local skills are retained as installed, including user-authored/customized material. A missing source/license is not represented as an open-source license grant.

Excluded provider-managed materials are listed in inventory.json with reinstall status. Obtain those through the original application/plugin provider.

The backup does not claim authorship of imported material, functional parity across environments, or independent validation of third-party design/research claims.

- Additional OpenAI PDF, Presentations and Spreadsheets snapshots: the original manifests explicitly declare MIT and identify OpenAI as author. Each is preserved as source-plugin-manifest.json; see licenses/OpenAI-plugin-MIT.txt for the MIT terms with OpenAI attribution. Connector registration and host runtime services are not copied. Other provider-managed plugin manifests declare Proprietary, except documents which has explicit extraction/distribution restrictions.
