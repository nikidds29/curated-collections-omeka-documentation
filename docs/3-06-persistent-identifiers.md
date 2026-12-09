---
layout: default
title: "3.6 Persistent identifiers"
nav_order: 306
---

# Persistent identifiers

*Make your collection, and the items in it, citable and findable for the long term.*

A **persistent identifier (PID)** is a long-lasting reference to a digital resource. Unlike an ordinary web address, a PID is designed to keep working even if the resource moves to a new website or domain. PIDs make your collection citable, help others find it, and are a core part of making data FAIR (see [Making your data FAIR](3-01-making-your-data-fair.md)).

There are two levels where PIDs matter in Omeka-S:

- **The collection as a whole:** a DOI for your published collection or dataset, so it can be cited like a publication.
- **Individual items:** a PID for each item, so people can cite and link to a single record.

## Types of persistent identifier

### Identifiers for collections, datasets and items

| Identifier | What it is | Typical use |
| --- | --- | --- |
| **DOI** (Digital Object Identifier) | Resolves through `https://doi.org/`. For research data, DOIs are issued by DataCite. | Citing a published dataset or collection |
| **ARK** (Archival Resource Key) | A free identifier scheme for archives and cultural heritage. Requires a Name Assigning Authority Number (NAAN). Resolves through `https://n2t.net/`. | Identifying individual items or records |
| **Handle** | The system that underpins DOIs. Also available directly, for example through the ARDC Handle Service. | Identifying repository records |
| **PURL** (Persistent URL) | A web address that redirects to the current location of a resource. | Stable links to pages or vocabularies |
| **URN** (Uniform Resource Name) | A location-independent name, such as `urn:isbn:`. | Library and publishing standards |

### Identifiers for people, organisations and projects

Your collection's metadata can also use PIDs to identify who made it and where it came from:

| Identifier | Identifies | Where to use it in Omeka-S |
| --- | --- | --- |
| **ORCID** | Researchers and contributors | Creator and contributor fields, and in your collection's DOI metadata |
| **ROR** (Research Organization Registry) | Research organisations, such as your university | Publisher or funder fields |
| **RAiD** (Research Activity Identifier) | Research projects. Issued in Australia by the ARDC. | Linking your collection to the project that produced it |

> **Note:** Having a PID doesn't make a resource persistent by itself. Someone has to keep the PID's metadata and target URL up to date when things move. Plan who will be responsible for this.

## Getting a DOI for your collection

> **Curated Collections:** At the end of data gathering, the SIH team migrates your collection to an **RO-Crate** (see [RO-Crate and digital preservation](3-07-ro-crate-digital-preservation.md)), and the RO-Crate is **assigned a DOI automatically**. You don't need to do anything to get that DOI.
>
> **This section is for researchers who also want a DOI for their live Omeka-S collection**, for example to cite it before data gathering ends. Curated Collections doesn't mint or manage DOIs for live collections, so you arrange this yourself, through a repository, and you are responsible for keeping it up to date.

A DOI tells people that your collection is a stable, citable research output. DOIs for research data are minted by repositories. To get one for your live collection, you create a record in a repository that describes the collection and links to your Omeka-S site. The repository mints a DOI for that record, and the record becomes the DOI's **landing page**.

> **Why not the ARDC?** The ARDC provides the national DataCite DOI service, but it doesn't mint DOIs for individual researchers or projects. Institutions mint DOIs through it, for content their own repositories are responsible for.

### Where to get a DOI

Which repository you use depends on your institution.

| Your situation | Repository | How you get the DOI |
| --- | --- | --- |
| **Your institution has a Figshare-based repository** | Your institution's repository | Your institution's repository mints the DOI when your record is published, and the institution manages it. Records are usually listed in [Research Data Australia](https://researchdata.edu.au/). |
| **Your institution doesn't have one** | [Zenodo](https://zenodo.org/) | Zenodo mints a DOI automatically when your record is published. It's free and not-for-profit, run by CERN. |

**Australian universities with a Figshare-based repository** include Adelaide, Federation, La Trobe (OPAL), Macquarie (Research Data Repository), Melbourne (Melbourne Figshare), Monash (Bridges), Newcastle (Open Research Newcastle), RMIT (RMIT Research Repository) and Swinburne. This list may not be complete, and institutions change platforms, so check with your library if you're not sure.

> ⚠️ **One DOI for your live collection.** Get it from one repository only. Don't create records for the same live collection in both your institution's repository and Zenodo.

#### Creating a record in your institution's Figshare repository

1. Contact your library or research data team first. Ask whether they will mint a DOI for a record that describes your live Omeka-S collection and links to it, and what they need from you. Policies vary between institutions.
2. Log in to your institution's repository with your university account.
3. Create a new item and choose **Dataset** as the item type.
4. Complete the metadata, using your collection's title, creators (with ORCIDs), description, keywords and licence. Add the address of your Omeka-S site as a link to where the collection can be accessed.
5. Upload any files your library asks for, such as a CSV export of your collection's metadata.
6. If you need the DOI before the record is published, use **Reserve DOI**.
7. Submit the item. Many institutions review records before they are published.

#### Creating a record in Zenodo

1. Log in to [Zenodo](https://zenodo.org/), using your ORCID if you have one.
2. Create a **New upload** and choose **Dataset** as the resource type.
3. Upload a file that represents your collection, such as a CSV export of its metadata, or a document describing the collection. Zenodo records are built around files.
4. Complete the metadata, as above, and add the address of your Omeka-S site as a related work.
5. If you need the DOI before publishing, select **Get a DOI now** to reserve it.
6. Publish the record. The DOI is registered when the record is published.

> 💡 **When your collection changes.** You can edit the record's description and metadata at any time. For major changes, upload a new version of the same record rather than creating a new one. Zenodo gives every version its own DOI, plus one DOI that always points to the latest version. Use the latest-version DOI in your site's citation.

### Linking your live-collection DOI to your RO-Crate DOI

When your RO-Crate is assigned its DOI, your collection will have two DOIs: one for the live collection and one for the fixed RO-Crate. They are different things, but people need to be able to tell how they relate.

- Add the RO-Crate's DOI to your repository record as a related work.
- Tell readers which to cite. Cite the **live-collection DOI** to refer to the collection in general, and the **RO-Crate DOI** for the fixed version, for example in a thesis or when results need to be reproducible.
- If your Omeka-S site moves or is taken down, update your repository record so that it points readers to the RO-Crate. A DOI can't be deleted once it is published.

### Before you request a DOI for your live collection

Check that your collection meets the usual requirements:

- ☐ Your collection is **publicly available** at a stable web address.
- ☐ The collection is **part of the scholarly record** and you intend it to **remain available**.
- ☐ You can supply the **required metadata**: title, creator(s), publisher, publication year and resource type (for example *Dataset*).
- ☐ You've checked that everything in the record can be shared publicly, including media rights, sensitive data and culturally restricted material.
- ☐ You've decided **who will keep the record and its DOI up to date**, including after the project ends.
- ☐ You've added ORCIDs for creators and a ROR for your institution where possible.

See also the [Pre-publication checklist](4-01-pre-publication-checklist.md).

### Where the DOI should go on your Omeka-S site

Once you have a DOI, make it visible wherever someone might want to cite your collection:

1. **Home page or About page.** Add a *How to cite this collection* section with a full citation that includes the DOI as a link, for example:

   > Surname, Given name (Year). *Collection title* [Data set]. Publisher. https://doi.org/10.xxxx/xxxxx

2. **Site footer.** Add the DOI or a short citation to the footer so it appears on every page.
3. **Collection item set.** If your collection is organised as an item set, record the DOI on it in an identifier field such as `dcterms:identifier` or `bibo:doi`.
4. **Version information.** If you mint a new DOI for each major version, show the version number and last-updated date next to the citation.

> 💡 **Tip:** Always write DOIs as full links (`https://doi.org/10.xxxx/xxxxx`), not as `doi:10.xxxx` or a bare number, so they are clickable and machine-readable. In Omeka-S, enter them with the **URI** data type.

## Persistent identifiers for individual items

By default, every Omeka-S item has a web address based on its internal number (for example `.../s/my-site/item/42`). These addresses are stable while your installation stays the same, but they break if the collection moves to a new domain or platform.

You can strengthen item-level identification in two ways.

### 1. Record a stable identifier in the item's metadata

Give every item a unique, stable identifier in its metadata, such as `PH-1901-042`, using `dcterms:identifier` or `schema:identifier`. This doesn't resolve on its own, but it stays with the record wherever it goes. It's also what other systems, and the PID modules below, can use to find existing identifiers. See the [Pre-publication checklist](4-01-pre-publication-checklist.md#3-identifiers-and-linked-data).

### 2. Mint a resolvable PID for each item with a module

Omeka-S modules can create or attach a resolvable PID (an ARK or DOI) for each item. When someone opens the PID in a browser, it resolves to a page for that item.

## Omeka-S modules for persistent identifiers

| Module | Developer | Identifiers | What it does |
| --- | --- | --- | --- |
| [Persistent Identifiers](https://omeka.org/s/modules/PersistentIdentifiers/) | Omeka Team | ARKs (local, or through EZID for existing EZID users) and DOIs (through DataCite) | Creates, imports and assigns PIDs to items. Resolves each PID to a stable landing page for the item. |
| [Ark & Noid](https://omeka.org/s/modules/Ark) | Daniel Berthereau | ARKs | Creates ARKs and can use them as item URLs instead of internal numbers. Requires the Common module. Use with the Clean Url module to apply ARK links across the site. |
| [Quark](https://omeka.org/s/modules/Quark) | BibLibre | ARKs (UUID-based) | A simpler alternative to Ark that doesn't need an external library, and is faster with large collections. |

> ✏️ **Content needed (Curated Collections):** Which PID module, if any, is installed on Curated Collections, and whether item-level PIDs are available to all projects.

### Using the Persistent Identifiers module

Official documentation: [Omeka-S user manual: Persistent Identifiers](https://omeka.org/s/docs/user-manual/modules/persistentidentifiers/)

**Setting up** (Global Administrator or Supervisor only):

- Choose **one PID service** for minting: local ARK, DataCite DOI, or EZID ARK.
- **Local ARKs** need a free NAAN from the ARK Alliance.
- **DataCite DOIs** need your institution's DataCite repository prefix, ID and password. You must also map five required fields: Title, Creator, Publisher, Publication Year and Resource Type. The Resource Type value must exactly match a DataCite term.
- Choose whether to **assign PIDs to new items automatically**, which fields to check for **existing PIDs** (such as `dcterms:identifier`), and optionally a field to **store** each PID in.

**Assigning PIDs:**

| Method | How |
| --- | --- |
| New items | If automatic assignment is on, each new or imported item gets a PID. If a configured field already holds a PID, that PID is used instead. Enter existing PIDs before the first save. |
| One item | Edit the item, open the **Advanced** tab, click **Mint PID**, then **Save**. |
| Many items | On the Items page, select items, choose **Batch edit**, set **Persistent Identifiers** to **Mint PIDs**, then **Save**. |

> ⚠️ **Removing a PID breaks every link that points to it.** Only remove a PID if you're sure, and never reuse it for a different item. Also note that users below Supervisor can't switch off automatic assignment, which can create PIDs by accident.

## Further reading

- [Zenodo help: creating records](https://help.zenodo.org/docs/deposit/about-records/)
- [Figshare user guides](https://info.figshare.com/user-guide/)
- [ARDC DataCite DOI service](https://documentation.ardc.edu.au/doi/introduction-to-the-doi-fabrica-service) (for institutions)
- [University of Sydney Library: Persistent identifiers](https://library.sydney.edu.au/support/publishing/making-your-research-findable/dois-and-isbns)
- [Omeka-S user manual: Persistent Identifiers module](https://omeka.org/s/docs/user-manual/modules/persistentidentifiers/)
- [Linked open data](3-02-linked-open-data.md)
