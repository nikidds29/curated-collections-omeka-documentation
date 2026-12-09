---
layout: default
title: "3.1 Making your data FAIR"
nav_order: 301
---

# Making your data FAIR

*Future-proof your data!*

> 📄 **[Download this guide as a PDF](../downloads/CC-FAIR-Data-Access.pdf)**

Making your data accessible and usable in the future means making your data FAIR. Adopting the FAIR principles makes it easier for others to find and reuse your data, increasing potential collaboration opportunities and ensuring acknowledgement of your data in other publications.

FAIR is a structured framework to manage the information about your research collection and ensure it is *findable, accessible, interoperable, and reusable* (F.A.I.R) in the long-term.

The FAIR principles are designed to make it easier for humans and machines to locate, access and use your data, while promoting long-term data impact and preservation.

Making your data FAIR does not mean it has to be open, as some data is sensitive or subject to privacy and/or security restrictions. FAIR means that even if restrictions apply to the data, the conditions governing access are clear and transparent.

## The four FAIR principles

Let’s take a closer look at the four pillars of the FAIR principles.

![The four FAIR principles, Findable, Accessible, Interoperable and Reusable, each shown with an icon](images/fair-data-access/image1.png)

*Figure source: <https://openscience.eu/article/infrastructure/guide-fair-principles>*

### Findable

This means that the data has enough information (metadata) to be discoverable by humans and machines. This includes:

- Assigning the data a persistent identifier (eg. DOI or URL)

- Ensuring that the information about the data (metadata) is sufficiently descriptive

- Indexing the data in searchable resources

### Accessible

This means that, once found:

- The data is retrievable using a standard communication protocol (eg. HTTP, HTTPS, FTP)

- There is a well-documented path for people and machines to download the data

- If the data is sensitive, there is a functioning authentication system to control access

- The information describing the data (metadata) is accessible even if the data is not

### Interoperable

This means that the data can be easily integrated with other data and applications for analysis, storage and processing. This includes:

- Using standard vocabularies or data dictionaries to describe your data

- Referencing and describing relationships to other data

### Reusable

This means your data contains sufficient information to ensure it can be reused, including:

- Clear licencing and rights statements that are machine readable

- Information about the provenance of the data

- Use discipline-specific metadata schema to ensure it is accessible to other researchers in the domain

## Assess how FAIR your data is

The Australian Research Data Commons provides an online [FAIR data assessment tool](https://ardc.edu.au/resource/fair-data-self-assessment-tool/).

The tool asks these questions to help assess your data against the FAIR principles.

| <span class="smallcaps">Principle</span> | <span class="smallcaps">Question</span>                                                         | <span class="smallcaps">Comments</span>                |
|------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| FINDABLE                                 | Does the dataset have identifiers assigned?                                                     | DOI, PURL, handle, URL                                 |
|                                          | Is the dataset identifier included in all metadata records describing the data?                 | Does the citation of the data include the DOI/URL etc? |
|                                          | How is the data described by the metadata record?                                               | Machine-readable or text-based?                        |
|                                          | What type of searchable repository or registry is the metadata record in?                       | Public? Local?                                         |
| ACCESSIBLE                               | How accessible is the data?                                                                     | Public? Private?                                       |
|                                          | Is there access to the data online? (pending access approval)                                   | Web? Download? No access?                              |
|                                          | Will the metadata record remain accessible even if the data isn’t?                              |                                                        |
| INTEROPERABLE                            | What file format is the data available in?                                                      | Structured? Unstructured? Machine readable?            |
|                                          | What types of vocabularies are used to describe data elements?                                  | Published vocabularies, data dictionaries              |
|                                          | How is the relationship to other data described in the metadata?                                | Resource description framework, URI                    |
| REUSABLE                                 | Are the licencing and usage rights included in the metadata?                                    | Licence URL (eg. Creative commons)                     |
|                                          | Does the information about the data include enough detail about provenance to facilitate reuse? | Standard schema? Machine-readable? Structured?         |

## The policy context: Curated Collections

Curated Collections is hosted on the Commonwealth National Collaborative Research Infrastructure Strategy (NCRIS) facility managed by the Australian Research Data Commons.

NCRIS policy requires that:

> *data generated, created, captured or stored by NCRIS funded projects will be made available to the wider research community based on the F.A.I.R. principles.*

The Australian Research Data Commons also requires the [FAIR principles](https://www.nature.com/articles/sdata201618) to be applied to its own materials and to outputs from co-investment projects.

## References

This module has been developed using the following resources:

Australian Research Data Commons. (2025). FAIR policy: ARDC or ARDC co-invested materials. Zenodo. https://doi.org/10.5281/zenodo.6558998.

Australian Research Data Commons. (2025). FAIR guideline for ARDC co-investment project data outputs (Version 1.6.1). Zenodo. https://doi.org/10.5281/zenodo.17220947

Australian Research Data Commons. (2025). Making Data FAIR. <https://ardc.edu.au/resource-hub/making-data-fair/>.

Australian Research Data Commons. (2024). FAIR Data Training Resources. <https://ardc.edu.au/resource/fair-data-training-resources/>.

Department of Education. *National Collaborative Research Infrastructure Strategy 2023 Guidelines*. 2023. Accessed May 7, 2025. <https://www.education.gov.au/national-research-infrastructure/resources/national-collaborative-research-infrastructure-strategy-2023-guidelines>

GO FAIR. (n.d.). FAIR Principles. <https://www.go-fair.org/fair-principles/>

Open Science EU. (n.d.). A Guide to the FAIR Principles: Best Practices for Data Handling. <https://openscience.eu/article/infrastructure/guide-fair-principles>

Stokes, L., Liffers, M., Burton, N., Martinez, P. A., Simons, N., Russell, K., McCafferty, S., Ferrers, R., McEachern, S., Barlow, M., Brady, C., Brownlee, R., Honeyman, T., & Quiroga, M. del M. (2021, July 13). ARDC FAIR Data 101 self-guided. Zenodo. https://doi.org/10.5281/zenodo.5094034
