---
layout: default
title: "1.3 Research data management"
nav_order: 103
---

# Research data management

*Plan how you will manage your data before you download and install Omeka-S.*

> ⚠️ **Complete this step first.** Curated Collections is a self-service model. Before you download, install or set up Omeka-S, you need to understand research data management (RDM) and complete a data management plan (DMP) for your collection. The rest of this guide assumes you have done this.

Omeka-S is a tool for building, describing and publishing a collection. It doesn't decide for you what data you can collect, who owns it, who may see it, how long you must keep it or where it will live once your project ends. Those are research data management decisions, and they need to be made, and written down, before any data goes into Omeka-S. Decisions that are easy at the planning stage, such as choosing a licence, agreeing ownership with collaborators or getting community consent, can be hard or impossible to fix once a collection is public.

## What is research data management?

Research data management is everything you do to look after your research data across the life of a project: planning, collecting, organising, describing, storing, protecting, sharing, publishing, keeping and, eventually, disposing of it.

In most Curated Collections projects, the metadata *is* the research data (see [Getting started](2-02-getting-started.md#what-is-omeka-s)). The records you create about people, places, objects and events are a research output in their own right, so they need the same care as any other research dataset.

## Why it matters

Good research data management is not optional. In Australia it is part of:

- **The [Australian Code for the Responsible Conduct of Research](https://www.nhmrc.gov.au/about-us/publications/australian-code-responsible-conduct-research-2018) (2018)**, which requires researchers to manage data and primary materials responsibly and requires institutions to support them in doing so.
- **Funder requirements.** Since 2020 the Australian Research Council (ARC) has required a completed data management plan before a National Competitive Grants Program project starts. The plan is not usually assessed, but you must be able to provide it on request.
- **Your institution's policies** on research data, ethics, intellectual property and records retention.
- **Ethics approvals**, which can limit how data is collected, analysed, stored and published.
- **Indigenous data governance.** Where a collection includes Aboriginal and Torres Strait Islander data, knowledge or cultural material, Indigenous data sovereignty, the CARE Principles and Indigenous Cultural and Intellectual Property (ICIP) apply (see [Indigenous data governance](3-05-indigenous-data-governance.md)).

It also protects you. A plan makes it clear who is responsible for what, reduces the risk of losing data, and makes it far easier to make your collection [FAIR](3-01-making-your-data-fair.md) and to share and preserve it later.

## The national context

### The ARDC Research Data Management Framework for Institutions

The Australian Research Data Commons (ARDC) developed the [Research Data Management Framework for Institutions](https://ardc.edu.au/resource/research-data-management-framework-for-institutions/) (2023) with 25 Australian universities through its Institutional Underpinnings program. It sets out a national, coordinated approach to institutional RDM, in line with the Australian Code. The ARDC's [Australia's Research Data Management Framework](https://ardc.edu.au/multiproject/australias-research-data-management-framework/) page describes the projects that tested it in universities between 2021 and 2022.

The framework names 19 essential elements of research data management. Nine were the immediate focus:

| Element | What it means for your collection |
| --- | --- |
| **RDM planning** | Plan how your project's data will be managed and record it in a data management plan. |
| **Active research data management** | Use institution-endorsed infrastructure to store and manage data while the project is running. |
| **Sensitive research data** | Identify and protect data that could harm people, communities, the environment or society if disclosed or mishandled. |
| **Open research and data publication** | Make the data behind your research available, where appropriate, to support integrity, reuse and collaboration. |
| **Research data retention and disposal** | Decide what happens to your data at the end of the project, balancing legal requirements, integrity and future reuse. |
| **Research data appraisal** | Review collections to decide what still has value and what must be kept. |
| **Policy** | Follow your institution's RDM policy, which sets out roles, responsibilities and procedures. |
| **Support, training and guidance** | Use the RDM training and support your institution and library provide. |
| **Culture change** | Treat good data practice as part of normal research, not an afterthought. |

The other ten elements are data sharing and access, cybersecurity, data ownership, digital preservation, funding and sustainability, governance, identifiers and metadata, non-digital material, standards and guidelines, and Indigenous data management. Most of them come up in a Curated Collections project, and the [RDM plan template](1-04-rdm-plan-template.md) asks about each one that does.

As a researcher, the framework expects you to:

- plan how your data will be managed, ideally in a data management plan
- use your institution's endorsed storage and services rather than personal or unapproved tools
- take part in the institutional processes that planning triggers, such as storage requests, ethics review and retention.

### The HASS and Indigenous Research Data Commons RDM overview

The [HASS and Indigenous Research Data Commons (HASS&I RDC) RDM conceptual overview](https://rse-cep.org/architecture/hass-rdc-rdm-concept-overview/) builds on the ARDC framework for humanities, arts and social sciences (HASS) and Indigenous research. It is a draft for public review, open for feedback until 1 July 2027. It links each stage of research to the infrastructure that supports it, which makes it a useful way to see where Omeka-S fits.

The overview describes **five core activities**:

| Activity | What it involves | In a Curated Collections project |
| --- | --- | --- |
| **Plan** | Write a data management plan, informed by ethics and policy. Treat it as a living document. Get any ethics approvals. | Complete the [RDM plan template](1-04-rdm-plan-template.md), get ethics approval if needed, and agree ownership, rights and community consent. **This page.** |
| **Collect** | Gather new data, use existing unpublished data under licence or agreement, or reuse data from archives, libraries and other repositories. | Research, transcribe, digitise and gather source records and media. Check the rights for every source. |
| **Process / describe** | Prepare raw data for analysis and describe it with consistent metadata and documentation. | Design your data model, [clean your data](2-08-data-cleaning.md), choose [controlled vocabularies](2-07-controlled-vocabularies.md), and [add items](2-04-adding-items.md) or [import them](2-09-csv-import.md) into Omeka-S. |
| **Analyse** | Any research use of the data, including close reading, curation, visualisation, annotation and computational methods. | Curate, link, map and query your collection in Omeka-S. |
| **Deposit / publish** | Make data findable and accessible as part of the scholarly record, in a managed repository with identifiers and access control. | Publish your Omeka-S site. At the end of data gathering, the SIH team migrates your collection to [RO-Crate](3-07-ro-crate-digital-preservation.md). |

The cycle loops back: published data is reused, and that reuse starts with a new plan.

The overview also sorts infrastructure into three kinds:

- **Administrative systems**, such as data management planning tools, ethics systems and research information systems.
- **Research workspaces**, where day-to-day work happens: cloud computing, working storage, analysis tools. The overview flags **personal devices as high risk**, because they usually lack backup, access control and oversight.
- **Archival repositories**, which give data long-term persistence, persistent identifiers, clear licensing and access control. Examples include institutional repositories, discipline and national repositories, GLAM (galleries, libraries, archives and museums) collections, and public archives such as Zenodo.

> **Curated Collections:** An Omeka-S installation is a research workspace and a publication platform. It is **not** an archival repository. All Curated Collections installations are hosted on the ARDC's Nectar Research Cloud. The Sydney Informatics Hub (SIH) team looks after updates, security and backups, and at the end of data gathering migrates your collection to RO-Crate so it is preserved independently of the site. Installing and setting up Omeka-S is self-service.

The overview names the frameworks that shape research data in HASS and Indigenous research. Several already have their own pages in this guide:

- the Australian Code for the Responsible Conduct of Research
- the [FAIR Principles](3-01-making-your-data-fair.md)
- the [CARE Principles](3-05a-care-principles.md) for Indigenous data governance
- [Indigenous Cultural and Intellectual Property (ICIP)](3-05c-cultural-rights.md), and the Framework for the Governance of Indigenous Data
- funder agreements, institutional policies, ethics agreements and [data licensing](3-03-copyright-and-licensing.md).

## Before you install Omeka-S: checklist

Work through these steps in order. Don't download or install Omeka-S until every box is ticked.

1. **☐ Read your institution's RDM policy** and find your local RDM support (usually the library or research office).
2. **☐ Complete the [Curated Collections RDM plan template](1-04-rdm-plan-template.md)** ([download it as a Word file](../downloads/CC-RDM-Plan-Template.docx)). If your institution has its own data management planning tool, complete that as well, or use the template to prepare your answers for it.
3. **☐ Get ethics approval**, if your project involves people, personal information, or Aboriginal and Torres Strait Islander communities, knowledge or material. Make sure what you plan to publish matches what the approval allows.
4. **☐ Agree ownership, roles and responsibilities** in writing with collaborators, partner organisations and, where relevant, communities.
5. **☐ Check the rights for your sources** and choose a licence for your collection (see [Copyright and licensing](3-03-copyright-and-licensing.md)).
6. **☐ Identify any sensitive or culturally restricted data**, and decide how it will be handled, including what must never be uploaded to a public site.
7. **☐ Arrange endorsed storage** for working files and backups. Don't rely on a personal laptop or USB drive.
8. **☐ Plan the end of your project:** when data gathering will finish (so the SIH team can migrate your collection to RO-Crate), how long the data must be kept, and whether your institution or funder also requires you to deposit it in a repository.
9. **☐ Get your plan reviewed and approved** by your supervisor, chief investigator or data steward, as your institution requires.
10. **☐ Save your plan somewhere you will find it again.** It is a living document: review it at each milestone and whenever something important changes.

When all ten steps are done, continue to [Getting started](2-02-getting-started.md).

## Further reading

- [HASS and Indigenous Research Data Commons RDM: a conceptual overview](https://rse-cep.org/architecture/hass-rdc-rdm-concept-overview/) (RSE-CEP, draft)
- [Research Data Management Framework for Institutions](https://ardc.edu.au/resource/research-data-management-framework-for-institutions/) (ARDC, 2023)
- [Australia's Research Data Management Framework](https://ardc.edu.au/multiproject/australias-research-data-management-framework/) (ARDC)
- [Data management planning](https://researchtoolkit.library.curtin.edu.au/data/research-data-management/data-management-planning/) (Curtin University Library Research Toolkit), including example plans from several disciplines
- [Australian Code for the Responsible Conduct of Research](https://www.nhmrc.gov.au/about-us/publications/australian-code-responsible-conduct-research-2018) (NHMRC, ARC and Universities Australia, 2018)
