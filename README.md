[![CEDS Ontology Logo](https://github.com/CEDStandards/CEDS-Ontology/raw/main/res/CEDS-Ontology-Logo.png "CEDS Ontology")](/CEDStandards/CEDS-Ontology/blob/main/res/CEDS-Ontology-Logo.png)

# CEDS Ontology

The CEDS Ontology is a new way of looking at CEDS. An ontology serves to define entities and the connections between them. In education, we categorize Organizations into types such as a K12 School, a Postsecondary Institution, or an Early Learning Program. We can also describe the relationship that exists between a Person and that Organization such as Enrollment, Assignment, or Employment. The CEDS Ontology builds on the CEDS Integrated Data Store model by not only demonstrating relationships exist between elements through Primary and Foreign Key relationships, but by providing definitions and meaning about those relationships through Object Properties.

The purpose of the Ontology is to describe CEDS at the most granular level possible. From this machine-readable understanding, additional resources can be created such as JSON, JSON-LD, XML, and a host of other machine-readable standards. It also makes it easier to link CEDS to other ontologies and standards using equivalencies (an indication when one standard's element is equivalent to another standard's element), making translation a much more intuitive machine-readable process. We can now indicate where CEDS ends and another standard begins, enabling the adoption of multiple standards in the same ecosystem.

## Current Status

The CEDS Ontology is an actively maintained, production release, now aligned with CEDS Version 14. Each CEDS alignment release updates the Ontology's classes, object properties, and datatype properties to stay in sync with the official, community-approved list of CEDS Elements.

We continue to welcome community review and contributions:

**Ontology Review.** Comments and questions related to the project are always welcome — please respond to others' comments too. To comment, simply open an [issue](https://github.com/CEDStandards/CEDS-Ontology/issues). Commenting requires a free GitHub account.

## Resources

The Ontology's primary files are in the [src](https://github.com/CEDStandards/CEDS-Ontology/tree/main/src) folder.

Additional resources are available in the [doc](https://github.com/CEDStandards/CEDS-Ontology/tree/main/doc) folder, including the CEDS Ontology Guide, which provides further detail on the entities within the Ontology, and an interactive graph explorer for visualizing Ontology classes and their relationships.

### Ontology Explorer (web page)

[`index.html`](index.html) is a browser-based explorer for the ontology. It reads `src/CEDS-Ontology.rdf` directly, so it always reflects the current file. It offers:

- Search across classes, option sets, properties and option values.
- A side panel that explains each term: its definition, place in the class hierarchy, properties (own and inherited), allowed values and edit history. A breadcrumb trail records the terms you visit.
- A plain-language Q&A chat. By default it runs in **demo mode**, with no API key and no AI: answers are built from the ontology itself, and every term they mention links into the side panel. Suggested questions and the side panel's *Explain this*, *Show an example* and *How does this relate…* buttons give scripted answers. Other questions are matched by keyword.
- **Explore / Split / Chat** buttons in the header (or Alt+1/2/3) switch between browsing full width, the term panel on top with the chat underneath (drag the divider to resize), and chatting full width.
- Optional AI answers: entering an Anthropic API key under **AI settings** switches the chat to Claude, which looks terms up with the same data. The key stays in the user's browser. You can also point the page at a proxy that holds an organization's key.

To publish it, enable GitHub Pages under *Settings → Pages* and deploy from the branch root. To run it locally, serve the folder over HTTP, because browsers block `fetch` from `file://` pages:

```
python -m http.server 8765
```

Then open http://localhost:8765.

Additional resources may be added over time for reviewing and using the Ontology. Feel free to contribute any you create for community use.

## Versioning

CEDS uses a customized version of [Explicit Versioning](https://github.com/exadra37-versioning/explicit-versioning). To keep the various CEDS Open Source projects in alignment with the CEDS Elements, we replace the concept of "disruptive" releases with "alignment" releases. These releases ensure that the data models stay in sync with the official, community-approved list of CEDS Elements. For the versions available, see the [tags on this repository](https://github.com/CEDStandards/CEDS-Ontology/tags).

## Authors

See the list of [contributors](https://github.com/CEDStandards/CEDS-Ontology/blob/main/Contributors.md) who participated in this project.

## License

This project is licensed under the Apache 2.0 License - see the [LICENSE](https://github.com/CEDStandards/CEDS-Ontology/blob/main/LICENSE) file for details.
