This document provides mappings between the Publication Manifest format and the EPUB 3 Package Document.

It does not include mappings for legacy or deprecated features of EPUB 3.

## 1. Structure

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [readingOrder](https://w3c.github.io/pub-manifest/#default-reading-order) | [spine](https://www.w3.org/publishing/epub3/epub-packages.html#sec-spine-elem) | Default progression through the content. EPUB uses references to the manifest, while the Package Document uses a list of resources. |
| [resources](https://w3c.github.io/pub-manifest/#resource-list) | [manifest](https://www.w3.org/publishing/epub3/epub-packages.html#sec-manifest-elem) | Identifies the resources of the publication. The EPUB manifest is the complete set of resources, while Pub Manifest uses a union of readingOrder and resources. |
| n/a | [metadata](https://www.w3.org/publishing/epub3/epub-packages.html#elemdef-opf-metadata) | The publication manifest does not use a special grouping for metadata -- all terms other than the readingOrder and resources are the equivalent of the EPUB metadata. |
| [links](https://w3c.github.io/pub-manifest/#links) | [metadata/link](https://www.w3.org/publishing/epub3/epub-packages.html#sec-link-elem) | Linked resources. EPUB does not separate linked resources from the other publication metadata. |
| (none) | [collection](https://www.w3.org/publishing/epub3/epub-packages.html#sec-collection-elem) | Collections are like mini-package documents within the package document. Accommodating them would require a manifest-like set of objects, presumably under a collections property. There seems to be limited to no uptake of collections in EPUB, however, despite a few specifications that use them (e.g., previews, indexes and dictionaries). |

## 2. Publication Information

### 2.1 Language and Direction

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [@context/language](https://w3c.github.io/pub-manifest/#manifest-lang-dir-global) | [package[@xml:lang]](https://www.w3.org/publishing/epub3/epub-packages.html#sec-package-elem) | Global manifest/package language declaration. |
| [@context/direction](https://w3c.github.io/pub-manifest/#manifest-lang-dir-global) | [package[@dir]](https://www.w3.org/publishing/epub3/epub-packages.html#sec-package-elem) | Global manifest/package direction declaration. |
| [term/language](https://w3c.github.io/pub-manifest/#manifest-lang-dir-local) | [metadata/meta[@xml:lang]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-xml-lang) | Local language overrides. |
| [term/direction](https://w3c.github.io/pub-manifest/#manifest-lang-dir-local) | [metadata/meta[@dir]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-dir) | Local direction overrides. |

### 2.2 Identifiers

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [id](https://w3c.github.io/pub-manifest/#canonical-identifier) | [package[@unique-identifier]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-package-unique-identifier) - [dc:identifier](https://www.w3.org/publishing/epub3/epub-packages.html#sec-opf-dcidentifier) | Unique identifier for the publication. |
| [dateModified](https://w3c.github.io/pub-manifest/#last-modification-date) + [id](https://w3c.github.io/pub-manifest/#canonical-identifier) | [release identifier](https://www.w3.org/publishing/epub3/epub-packages.html#sec-metadata-elem-identifiers-pid) | The release identifier technically doesn't exist as a property of the EPUB package document, but is a combination of the unique identifier and last modified date. A similar identifier can be constructed for a publication manifest if the corresponding properties are required by a profile. |
| n/a | [package/@version](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-package-version) | The version number is static across major versions of EPUB so it isn't necessary to replicate or store in the manifest. |

### 2.3 Conformance

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [type](https://w3c.github.io/pub-manifest/#publication-types) | `meta[@property=rdf:type]` | The type of publication. EPUB does not have an equivalent in the specification, but can be expressed as an `rdf:type` property. |
| [conformsTo](https://w3c.github.io/pub-manifest/#profile-conformance) | [dc:type](https://www.w3.org/publishing/epub3/epub-packages.html#sec-opf-dctype) | The profile the publication conforms to. EPUB uses reserved keywords instead of URLs for profiles, so these properties are not perfectly compatible. |


## 3. Resources

### 3.1 Declarations

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [LinkedResource/type](https://w3c.github.io/pub-manifest/#linkedresource-type) | (none) | This is schema.org-specific metadata and is not (cannot) be represented in EPUB. |
| [LinkedResource/url](https://w3c.github.io/pub-manifest/#linkedresource-url) | [item[@href]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-href) and [link[@href]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-href) | Location of the resource. No differences. |
| [LinkedResource/encodingFormat](https://w3c.github.io/pub-manifest/#linkedresource-encodingFormat) | [item[@media-type]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-item-media-type) and [link[@media-type]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-link-media-type) | Media type of the resource. No differences. |
| [LinkedResource/name](https://w3c.github.io/pub-manifest/#linkedresource-name) | (none) | The ability to provide an accessible name for resources is lacking in EPUB. |
| [LinkedResource/description](https://w3c.github.io/pub-manifest/#linkedresource-description) | (none) | The ability to provide an accessible description of resources is lacking in EPUB. |
| [LinkedResource/rel](https://w3c.github.io/pub-manifest/#linkedresource-rel) | [item[@properties]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-properties), [link[@properties]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-properties) and [link[@rel]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-link-rel) | The properties attribute is used in EPUB to identify characteristics of a resource but it is not an exact fit with link relations. The link element in EPUB includes a rel attribute, which is more directly equivalent, but link cannot be used for publication resources. |
| [LinkedResource/integrity](https://w3c.github.io/pub-manifest/#linkedresource-integrity) | [META-INF/signatures.xml](https://www.w3.org/publishing/epub3/epub-ocf.html#sec-container-metainf-signatures.xml) | Signing of resources is done in the signatures.xml file in EPUB, not in the package document. |
| [LinkedResource/duration](https://w3c.github.io/pub-manifest/#value-linked-resource) | [meta[@property= media:duration][@refines=idref]](https://www.w3.org/publishing/epub3/epub-mediaoverlays.html#sec-package-metadata) -> SMIL | Duration of a resource. EPUB only allows durations to be associated with SMIL files. |
| [LinkedResource/alternate](https://w3c.github.io/pub-manifest/#value-linked-resource) | [item[@fallback]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-item-fallback) | An alternate format representation of a resource. |
| -- | [item[@media-overlay]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-item-media-overlay) | How media synchronization compares to EPUB cannot be determined until the Synchronized Media document is completed. |
| n/a | [item[@id]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-id) and [link[@id]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-id) | Resources in the publication manifest are not referenced by identifier, so an identifier attribute is not included. The manifest could be extended for compatibility purposes, if needed. |

### 3.2 Importance

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| n/a | [Linear Content](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-itemref-linear) | The publication manifest does not require non-linear content in the reading order, so does not distinguish it. |


### 3.3 Relations

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [LinkedResource/rel= accessibility-report](https://w3c.github.io/pub-manifest/#accessibility-report) | [link[@rel=a11y:certifierReport]](http://www.idpf.org/epub/a11y/#sec-conf-reporting) | Accessibility report for the publication. EPUB use is defined in the Accessibility specification. |
| [LinkedResource/rel= contents](https://w3c.github.io/pub-manifest/#pub-table-of-contents) | [item[@properties=nav]](https://www.w3.org/publishing/epub3/epub-packages.html#sec-nav) | Identifies the document containing the table of contents. EPUB requires all navigation aids in the navigation document, so does not uniquely identify the resources within it. |
| [LinkedResource/rel= cover](https://w3c.github.io/pub-manifest/#cover) | [item[@properties= cover-image]](https://www.w3.org/publishing/epub3/epub-packages.html#sec-cover-image)  | EPUB only identifies cover images. Pub Manifest allows any resource to be identified as the cover. |
| [LinkedResource/rel= pageList](https://w3c.github.io/pub-manifest/#page-list) | [item[@properties=nav]](https://www.w3.org/publishing/epub3/epub-packages.html#sec-nav) | Identifies the document containing the page list. EPUB requires all navigation aids in the navigation document, so does not uniquely identify the resources within it. |
| [LinkedResource/rel= preview](https://w3c.github.io/pub-manifest/#preview) | [dc:type=preview](http://www.idpf.org/epub/previews/#sec-2.4) | A preview for the publication. EPUB use is defined in the Previews specification. EPUB defines entire publications as previews and also embeds previews using collections. |
| [LinkedResource/rel= privacy-policy](https://w3c.github.io/pub-manifest/#privacy-policy) | `link[@rel=privacy-policy]` | Privacy policy for the publication. EPUB does not have an equivalent in the specification, but could be expressed using a `link` once registered. |


## 4. Metadata

### 4.1 General Metadata

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [abridged](https://w3c.github.io/pub-manifest/#abridged) | `meta[@property=schema:abridged]` | Whether the publication is abridged. EPUB does not have an equivalent in the specification, but can be expressed as `schema:abridged` property. |
| [creators (artist, author, etc.)](https://w3c.github.io/pub-manifest/#creators) | [dc:creator](https://www.w3.org/publishing/epub3/epub-packages.html#sec-opf-dccreator), [dc:contributor](https://www.w3.org/publishing/epub3/epub-packages.html#sec-opf-dccontributor) + [meta[@role]](https://www.w3.org/publishing/epub3/epub-packages.html#sec-role) | Creators of the publication. EPUB "refines" the DC elements to add roles. |
| [datePublished](https://w3c.github.io/pub-manifest/#publication-date)  | [dc:date](https://www.w3.org/publishing/epub3/epub-packages.html#sec-opf-dcdate) | Date the publication was published. |
| [dateModified](https://w3c.github.io/pub-manifest/#last-modification-date) | [dcterms:modified](https://www.w3.org/publishing/epub3/epub-packages.html#last-modified-date) | Last modification date of the publication. |
| [duration](https://w3c.github.io/pub-manifest/#duration) | [meta[@property= media:duration]](https://www.w3.org/publishing/epub3/epub-mediaoverlays.html#sec-duration) | Total duration of the publication. |
| [inLanguage](https://w3c.github.io/pub-manifest/#language-and-dir) | [dc:language](https://www.w3.org/publishing/epub3/epub-packages.html#sec-opf-dclanguage) | Language of the publication. |
| [name](https://w3c.github.io/pub-manifest/#pub-title) | [dc:title](https://www.w3.org/publishing/epub3/epub-packages.html#sec-opf-dctitle) | Title of the publication. |
| [readingProgression](https://w3c.github.io/pub-manifest/#reading-progression-direction) | [spine[@page-progression-direction]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-spine-page-progression-direction) | The content flow direction. EPUB's use is more specifically tied to the expected rendering (e.g., page loading for fixed layouts). |
| [url](https://w3c.github.io/pub-manifest/#address)  | `meta[@property=schema:url]` | Address of the publication. EPUB does not have an equivalent in the specification, but can be expressed as `schema:url` property. |
| `dc:*` | [Dublin Core Optional Elements](https://www.w3.org/publishing/epub3/epub-packages.html#sec-opf-dcmes-optional-def) | <p>The following elements are not explicitly defined in the Publication Manifest specification: coverage, description, subject, format, relation, rights, source and subject.</p> <p>All of these can be included in a manifest, however, as the dc prefix is part of the initial context.</p> |
| n/a | [meta[@scheme]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-scheme) | The scheme attribute was created for EPUB to identify where code values (e.g., subjects, creators) are defined. Whether and how this would be represented in a publication manifest needs investigation. |

### 4.2 Metadata Association

EPUB 3 uses [meta[@refines]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-refines) and [link[@refines]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-refines) to tie together multiple related metadata statements, where the `refines` attribute references the ID of another element in the package document. This mechanism was introduced because it was not possible to nest metadata elements and remains backwards compatible with EPUB 2. The attribute is unnecessary in a publication manifest as metadata is not forced to be flattened. It would be possible to combine/flatten structures during translation. |


### 4.3 Rendition Metadata

The publication manifest specification can support EPUB's [fixed layout metadata](https://www.w3.org/publishing/epub3/epub-packages.html#sec-package-metadata-fxl), as the properties are already in a specially-prefixed vocabulary, but no use case exists yet for them.

The same is true for the [general properties](https://www.w3.org/publishing/epub3/epub-packages.html#sec-package-metadata-general) defined in that vocabulary.


### 4.4 Accessibility Metadata

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [accessibilityFeature](https://w3c.github.io/pub-manifest/#accessibility) | [meta[@property= schema:accessibilityFeature]](http://www.idpf.org/epub/a11y/#confreq-schema-accessibilityFeature) | Accessibility features of the publication. EPUB use is defined in the Accessibility specification. |
| [accessibilityHazard](https://w3c.github.io/pub-manifest/#accessibility) | [meta[@property= schema:accessibilityHazard]](http://www.idpf.org/epub/a11y/#confreq-schema-accessibilityHazard) | Potential hazards from the content. EPUB use is defined in the Accessibility specification. |
| [accessibilitySummary](https://w3c.github.io/pub-manifest/#accessibility) | [meta[@property= schema:accessibilitySummary]](http://www.idpf.org/epub/a11y/#confreq-schema-accessibilitySummary) | Human-readable summary of the accessibility. EPUB use is defined in the Accessibility specification. |
| [accessMode](https://w3c.github.io/pub-manifest/#accessibility) | [meta[@property= schema:accessMode]](http://www.idpf.org/epub/a11y/#confreq-schema-accessMode) | Access modes of the content. EPUB use is defined in the Accessibility specification. |
| [accessModeSufficient](https://w3c.github.io/pub-manifest/#accessibility) | [meta[@property= schema:accessibilityFeature]](http://www.idpf.org/epub/a11y/#confreq-schema-accessModeSufficient) | Sufficient set(s) of access modes that allow consumption of the content. EPUB use is defined in the Accessibility specification. |
| accessibilityAPI | [meta[@property= schema:accessibilityFeature]](http://www.idpf.org/epub/a11y/#confreq-schema-accessibilityAPI) | The accessibilityAPI property is optional metadata not typically recommended anymore. It can be expressed in Publication Manifest using the corresponding schema.org property, but is not a part of the specification. |
| accessibilityControl | [meta[@property= schema:accessibilityControl]](http://www.idpf.org/epub/a11y/#confreq-schema-accessibilityControl) | The accessibilityControl property is optional metadata not typically recommended anymore. It can be expressed in Publication Manifest using the corresponding schema.org property, but is not a part of the specification. |


## 5. Extensibility

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| [@context/{"prefix": "url"}](https://w3c.github.io/pub-manifest/#extensibility-manifest-properties) | [package[@prefix]](https://www.w3.org/publishing/epub3/epub-packages.html#attrdef-package-prefix) | Ability to define prefixes to import terms from additional vocabularies. EPUB uses a single attribute with whitespace-separated prefix/url definitions, whereas in a publication manifest each prefix is separately defined in the context. |
| [LinkedResource/rel= describedby](https://w3c.github.io/pub-manifest/#extensibility-linked-records) | [link[rel=record]](https://www.w3.org/publishing/epub3/epub-packages.html#sec-linked-records) | Linked metadata records. The "record" relation used by EPUB is not registered with IANA. |
