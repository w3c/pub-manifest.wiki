This document provides a mapping from the Publication Manifest format to EPUB's Package Document.

| Publication Manifest | EPUB 3 Package Document      | Explanation |
|----------------------|------------------------------|-------------|
| readingOrder         | spine                        | Default progression through the content. EPUB uses references to the manifest, while the Package Document uses a list of resources. |
| resources            | manifest                     | Identifies the resources of the publication. The EPUB manifest is the complete set of resources, while Pub Manifest uses a union of readingOrder and resources. |
| links                | metadata/link                | EPUB does not separate the links from the other publication metadata, but the links themselves 
| rel=contents         | item/properties=nav          | Identifies the document containing the table of contents. EPUB requires all navigation aids in the navigation document, so does not uniquely identify the resources within it. |
| rel=pageList         | item/properties=nav          | Identifies the document containing the page list. EPUB requires all navigation aids in the navigation document, so does not uniquely identify the resources within it. |
| rel=cover            | item/properties=cover-image  | EPUB only identifies cover images. Pub Manifest allows any resource to be identified as the cover. |
| @context/language    | package[@xml:lang]           | Global language declaration. |
| term/language        | *[@xml:lang]                 | Local language overrides. | 