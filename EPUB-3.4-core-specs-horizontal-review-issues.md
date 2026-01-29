## EPUB 3.4
### Key issues
- Added support for roll layouts in the new fixed layout section. See [issue 2791](https://github.com/w3c/epub-specs/issues/2791).
- Added AVIF as a core media type for images. See [issue 2794](https://github.com/w3c/epub-specs/issues/2794).
- Clarified that script modules, such as WebAssembly, fall under the existing exemption for resources not used by reading systems. See [issue 2649](https://github.com/w3c/epub-specs/issues/2649).
- Clarified that resources that HTML allows to be referenced from script elements are exempt. See [issue 2649](https://github.com/w3c/epub-specs/issues/2649).
- Added support for Internationalization Tag Set. See [issue 2732](https://github.com/w3c/epub-specs/issues/2732).
- Moved font obfuscation to outdated features. See [issue 2807](https://github.com/w3c/epub-specs/issues/2807).
- Added caution that SHA-1 is being phased out so other methods of protecting fonts than the font obfuscation are advised. See [issue 2807](https://github.com/w3c/epub-specs/issues/2807).
- Removed references to reflowable documents being allowed in spreads and clarified that spread placement properties only apply to pre-paginated documents. See [pull request 2844](https://github.com/w3c/epub-specs/pull/2844#issuecomment-3632673767).
- Added support for JPEG XL as a core media type for images. See [issue 2896](https://github.com/w3c/epub-specs/issues/2896).

### Additional comments
A major issues for this revision was to check again if there is any desire in the publishing community to support the html syntax of html given that the use of the xml syntax is now advised against. After surveying publishers, vendors, authoring tool and reading system developers, the general consensus was that any change now was not worth the disruption and the problems of html content not working/rendering with the existing publishing ecosystem. A publishing format that supports the html syntax and makes other moves away from an xml-first workflow is no longer in scope for EPUB 3 but will be considered for a successor format.

Similarly, the ability to add images in the spine without fallbacks was revisited with the addition of the new roll layout for fixed-layout documents (to make comic/manga production simpler). Again, the potential for problems this would invite - both in display and for accessibility - has put this out of scope for this revision and future work on EPUB 3 but could be revisited in a successor format.

## EPUB Reading Systems
 3.4
### Key issues
- Added support for roll layouts. See [issue 2791](https://github.com/w3c/epub-specs/issues/2791).
- Updated the [section on handling CSS](https://www.w3.org/TR/epub-rs-34/#sec-css), in particular the relationships between the user agent's and the creators' style sheets. See discussion in [issue 2762](https://github.com/w3c/epub-specs/issues/2762) and [pull request 2771](https://github.com/w3c/epub-specs/pull/2771).
- Added section on optional ITS markup support. See [issue 2732](https://github.com/w3c/epub-specs/issues/2732).
- Added a requirement that reading systems ignore markup and styling intended to hide content in the EPUB navigation document when it is included in the spine. See [issue 2687](https://github.com/w3c/epub-specs/issues/2687).

### Additional comments
TBD

## EPUB Accessibility 1.2
### Key issues
- Changed accessMode to a recommended property and accessModeSufficient to required to better reflect their usefulness is determining if a book will be readable. See [issue 2679](https://github.com/w3c/epub-specs/issues/2679).
- Added a11y:contactEmail to allow EPUB creators to include a contact email for additional accessibility info and to express concerns. See [issue 2702](https://github.com/w3c/epub-specs/issues/2702).

### Additional comments
The working group considered making WCAG 2.1 the minimum requirement for conformance to the standard but opted to leave conformance to 2.0 as the minimum for now (with conformance to the latest version of WCAG continuing to be a recommendation of the specification). WCAG 2.0 is still in use and not accepting conformance to it could discourage adoption in regions where legal frameworks do not enforce a higher standard.
