---
layout: default
title: "2.7 Controlled vocabularies and Value Suggest"
nav_order: 207
---

# Controlled vocabularies and Value Suggest

*Describe things consistently, and connect your collection to the wider web of data.*

A **controlled vocabulary** is an agreed list of terms used to describe things consistently. Instead of everyone typing their own version of a subject, place or name, you choose from the same list. Library subject headings are a familiar example.

## Why this matters: linked open data

Controlled vocabularies do two jobs, and both are part of making your collection **linked open data**:

- **Consistency inside your collection.** When every record uses the same term for the same thing, your collection is easier to search and browse, and your data stays clean (see [Data cleaning](2-08-data-cleaning.md)).
- **Connections beyond your collection.** When a term comes from a shared, published vocabulary, it carries a **URI**: a web address that identifies that exact person, place or concept. Other collections that use the same URI are describing the same thing, so people and computers can follow the links between them.

Omeka-S gives you three ways to do this:

| | Custom Vocab | Value Suggest | Adding a URI yourself |
| --- | --- | --- | --- |
| **What it is** | A list of terms you create inside Omeka-S | Suggested terms looked up from published vocabularies as you type | A URI you find in a published vocabulary and paste into a field |
| **Best for** | Terms specific to your project, such as a local list of document types | Widely used subjects, places, people and rights | When Value Suggest isn't available or doesn't cover the vocabulary you need |
| **What gets saved** | The term | The term and its URI | The URI, and a label if you add one |
| **Links beyond your collection?** | No, unless you build it from URIs | Yes | Yes |

These ideas are explained in more detail in [Linked open data](3-02-linked-open-data.md).

## Creating a controlled vocabulary

Use the **Custom Vocab** module to create your own list of terms for a field.

### 1. Plan your terms

Before you start, write down the terms you need. Keep them short and distinct, decide on spelling and capitalisation, and avoid two terms that mean the same thing. If a published vocabulary already covers what you need, use that through Value Suggest instead.

### 2. Create the vocabulary

1. Go to **Modules** > **Custom Vocab** in the left-hand menu and click **Add new vocab**.
2. Enter a **Label**: a clear name for the vocabulary, such as *Document types*.
3. Optionally, enter a **Language** code, such as `en`.
4. Choose a **Vocab type**:
   - **Terms:** a list of words or phrases. Enter one term per line.
   - **Items:** uses the items in one of your item sets as the list. Choose the item set. This is useful when the terms are themselves records in your collection, such as a set of people.
   - **URIs:** a list of URIs. Enter one per line, optionally followed by a space and a label (the URI, a space, then the term as you want it to appear). This gives you a local list that still links beyond your collection.
5. Click **Add**.

### 3. Attach the vocabulary to a field

Controlled vocabularies are attached to a field in a **resource template**.

1. Go to **Resource templates** and open the template you want to change.
2. Find the property, for example **Type**, and click the edit (pencil) icon.
3. In the drawer on the right, open **Other options**, and under **Data type**, choose your vocabulary.
4. Click **Set changes**, then **Save**.

### 4. Use it

When you add or edit an item that uses the template, the field shows your terms as a drop-down list. To add or change terms later, go back to **Custom Vocab** and click the edit button next to the vocabulary.

## Value Suggest

**Value Suggest** is a module that looks up terms in published vocabularies as you type, and saves both the term and its URI.

> **Curated Collections:** Value Suggest must be part of your Omeka-S installation. If you can't see Value Suggest vocabularies in the **Data type** list in your resource templates, it hasn't been installed. GeoNames also needs a GeoNames username to be set in the module's settings, or its suggestions may stop appearing.

Official documentation: [Omeka-S user manual: Value Suggest](https://omeka.org/s/docs/user-manual/modules/valuesuggest/)

### Choosing a vocabulary

Pick vocabularies that suit your collection and are already used in your field. Some of those available through Value Suggest:

| Vocabulary | Use it for |
| --- | --- |
| Library of Congress Linked Data Service (subject headings and name authorities) | Subjects and names |
| Getty vocabularies (AAT, TGN, ULAN) | Art and architecture terms, places, artists |
| GeoNames | Places |
| OCLC (FAST and VIAF) | Names and subjects |
| ORCID | Researchers |
| ROR | Research organisations |
| RightsStatements.org and Creative Commons | Rights and licences |
| PeriodO | Historical periods |

See the [Value Suggest module page](https://omeka.org/s/modules/ValueSuggest/) for the full list.

> ✏️ **Content needed (Curated Collections):** Recommended vocabularies for HASS and Indigenous collections, and when local or community-defined terms are more appropriate. For Aboriginal and Torres Strait Islander languages, see [AustLang language groups](3-05b-austlang-language-groups.md).

### Setting up a field

1. Go to **Resource templates** and open the template.
2. Find the property and click the edit (pencil) icon.
3. Under **Data type**, choose a Value Suggest vocabulary, for example **Getty: TGN**.
4. Click **Set changes**, then **Save**.

### Adding a term to a record

1. Open the item and go to the field that uses the vocabulary.
2. Start typing. A list of suggested terms appears.
3. Click the right term. Check the details shown to make sure it's the one you mean, such as the correct place among several with the same name.
4. Save the item. The term is shown on your site as a link to its record in the vocabulary.

> 💡 **Tip:** If you can't find a suitable term, don't force one that is only nearly right. Use the closest broader term, or add a local term with Custom Vocab.

### The "Same as" field

Many collections use Value Suggest on a **Same as** field (`schema:sameAs`). Same as says that the thing your item describes is the same thing described somewhere else. For example, an item about a person can be marked as the same as that person's record in the Getty Union List of Artist Names (ULAN), and an item about a place as the same as its record in the Getty Thesaurus of Geographic Names (TGN).

This is different from using a vocabulary in a field such as **Subject**. A subject term says what your item is *about*. Same as says what your item *is*. Same as is what lets other collections, and computers, recognise that your record and theirs are about the same person, place or thing.

## Adding an identifier without Value Suggest

If Value Suggest isn't available, or doesn't include the vocabulary you need, you can still link your items to published vocabularies by adding the URI yourself.

### 1. Find the URI

Search the vocabulary's own website and copy the URI of the right record. For example:

- **Getty vocabularies** ([vocab.getty.edu](https://vocab.getty.edu/)): URIs look like `http://vocab.getty.edu/tgn/…`
- **Library of Congress** ([id.loc.gov](https://id.loc.gov/)): URIs look like `http://id.loc.gov/authorities/names/…`

Copy the URI itself, not the address of a search results page.

### 2. Add it to the item

Add the URI to either the **Identifier** field or the **Same as** field. Set the field's data type to **URI**, and add a label, such as the name of the person or place, so visitors see a readable link.

### Identifier or Same as?

| Field | What it says | Use it when |
| --- | --- | --- |
| **Identifier** (`dcterms:identifier`) | "This is a code or reference that identifies this resource." | You are recording an identifier for the item: your own local ID (such as `PH-1901-042`), or an external identifier your project uses to refer to it. |
| **Same as** (`schema:sameAs`) | "The thing this item describes is the same thing described at this URI." | You are linking the item to an authority record for the same person, place or concept, such as a Getty or Library of Congress record. |

Both work, and both make the URI clickable for visitors. **Same as** is the more precise choice for links to Getty or Library of Congress records, because it states the relationship clearly and is widely understood by linked data tools. Keep **Identifier** for your own identifiers, so the two kinds of information don't get mixed up. If your resource template only has an Identifier field, a URI there is still much better than no link at all.

The reasons behind this, and how these links connect your collection to others, are explained in more detail in [Linked open data](3-02-linked-open-data.md).

## Using vocabularies with CSV Import

You can also add controlled vocabulary terms and URIs when you import a spreadsheet. See [Using controlled vocabularies and Value Suggest in CSV Import](2-09-csv-import.md#using-controlled-vocabularies-and-value-suggest-in-csv-import).

## Related pages

- [Linked open data](3-02-linked-open-data.md)
- [Data cleaning](2-08-data-cleaning.md)
- [CSV import](2-09-csv-import.md)
- [AustLang language groups](3-05b-austlang-language-groups.md)
- [Persistent identifiers](3-06-persistent-identifiers.md)
