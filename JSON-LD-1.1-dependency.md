This specification depends on JSON-LD 1.1, which is, at the time of finalizing this specification, the latest version of JSON-LD. I.e., a JSON-LD 1.0 processor raises errors if it processes a manifest as defined in this document.

However, the 1.1 dependency is restricted to the usage of the `@direction` term. If the manifest does not use this feature, it can be processed by a JSON-LD 1.0 processor provided the context reference `https://www.w3.org/ns/pub-context` is replaced by `https://www.w3.org/ns/pub-context-jsonld10`.

Note that this is relevant if and only if the manifest is indeed processed by a JSON-LD processor. As emphasized in [the document](https://www.w3.org/TR/pub-manifest/#manifest-jsonld), a user agent is _not_ required to be based on such a processor, in which case this dependency does not create any problems.

