# Background information for reviewers

## History

Despite its numbering (which has historical reasons) the current, 3.4 version is only the second version that is to be published as a W3C Recommendation. The first W3C EPUB Recommendation was the 3.3 version, which underwent due i18n review in 2021. Here are the pointers to the last review:

- [I18n self review, EPUB 3.4.](https://github.com/w3c/epub-specs/wiki/I18n-self-review,-EPUB-3.3.)
- [I18n review related issues and PR-s](https://github.com/w3c/epub-specs/issues?q=label%3Ai18n-needs-resolution%20OR%20label%3Ai18n-tracker)

EPUB 3.4 is mostly a maintenance release, with only a few changes affecting functionalities and conformance. We have collected the list of major changes in:

- [EPUB 3.4 core specs horizontal review issues](https://github.com/w3c/epub-specs/wiki/EPUB-3.4-core-specs-horizontal-review-issues)

The only relevant change is the [inclusion of Internationalization tag set (ITS)](https://www.w3.org/TR/epub-34/#sec-xhtml-its) into the Recommendation as valid attributes in EPUB content documents. We do not believe any of the changes would require re-opening a [closed issue or PR on internationalization](https://github.com/w3c/epub-specs/issues?q=label%3Ai18n-needs-resolution%20OR%20label%3Ai18n-tracker).

Nevertheless, this self-review has been done on the specifications as a whole.

## High-level overview of EPUB 3.4

(There is also a separate [EPUB Overview](https://www.w3.org/TR/epub-overview-34/) document; this section concentrates on what is relevant for the i18n review.)

The particularity of the EPUB is its structure (see also [the overview diagram](https://www.w3.org/TR/epub-overview-34/images/epub.svg)). At first approximation an EPUB instance is a packaged Web site. The real content are in XHTML + CSS, SVG + CSS, possibly MathML, images, etc. (The EPUB specification relies on the XML serialization of HTML, referred to as XHTML in this context.) The EPUB specification does not redefine these content specific formats, just refers to them. This also means that _most_ of the internationalization features on, say, typography, search on text, writing directions, localization of items like names or dates, etc. depend on the i18n features of those formats, and EPUB takes these granted. Because those formats are the subjects of W3C specifications with a rigorous i18n review, it is not necessary to perform those i18n reviews for the EPUB specification proper.

EPUB also refers to different approaches for [aural rendering](https://www.w3.org/TR/epub-34/#sec-aural-rendering), based on technologies like, for example, [SMIL](https://www.w3.org/TR/SMIL3/), [SSML](https://www.w3.org/TR/speech-synthesis11/), the usage of [pronunciation lexicons](https://www.w3.org/TR/pronunciation-lexicon/), or [CSS Speech](https://www.w3.org/TR/css-speech-1/). Here again, EPUB does not add any new features to those W3C specifications, and relies on the internationalization characteristics that are inherent to those technologies.

On the other hand, EPUB does add additional information and structure to the collection of content files. These are:

1. A set of XML files on the physical packaging format, called the [Open Container Format](https://www.w3.org/TR/epub-34/#sec-ocf).
2. A [navigation document](https://www.w3.org/TR/epub-34/#sec-nav) that is used by a reading system to display the table of contents. The navigation file is defined to be in XHTML format, using standard markup.
3. A [package document](https://www.w3.org/TR/epub-34/#sec-package-doc), essentially a set of metadata items that governs the behaviors of “Reading Systems”, i.e., the piece of software and/or hardware that presents the EPUB content to the end user. An example of such control is the final [layout](https://www.w3.org/TR/epub-34/#sec-layouts) of the publication. This document is defined in XML.

The Open Container Format has no user facing and/or textual content, it is therefore irrelevant as far as i18n is concerned. Also, because the navigation document is in XHTML, the aforementioned comment applies to it, too: its internationalization and localization features are dependent on the i18n features of XHTML + CSS.

The [package document](https://www.w3.org/TR/epub-34/#sec-package-doc), however, does include textual information that, directly or indirectly, does influence the behavior of reading systems and needs an i18n review. In other words _**this (self) review is done on the i18n features of the  [package document](https://www.w3.org/TR/epub-34/#sec-package-doc)**_.

A further fact on the package document that is important for this review: the “textual” elements, i.e., those XML elements within the package document that contain natural text (title, creator, subject, accessibility summary, etc.) are _not_ specified directly by the EPUB specification either. Those elements are all either [Dublin Core metadata terms and elements](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#section-3), controlled by the [Dublin Core™ Metadata Initiative (DCMI)](https://dublincore.org/), or [schema.org elements](https://schema.org), controlled by the schema.org process. The EPUB specification “just” uses them. The “native” elements in the specifications, i.e., XML elements defined in a namespace that is controlled by this Specification, are all “structural” elements, e.g., links, so-called spine items, etc., that do not contain textual content.

## Specification structure

The EPUB 3.4 specification family consists of four Recommendations in preparation:

- [EPUB 3.4](https://w3c.github.io/epub-specs/epub34/authoring/) specifies the content structure of an EPUB 3.4 document. This is the core specification for the authors of an EPUB 3.4 publication, and specifies the features described above.
- [EPUB Reading Systems 3.4](https://w3c.github.io/epub-specs/epub34/rs/) specifies the conformance requirements for EPUB 3.4 reading systems, which comprise stand alone reading applications, software embedded in a reading device, but also the behavior of a browser extension.
- [EPUB Accessibility 1.2](https://w3c.github.io/epub-specs/epub34/a11y/) specifies the content conformance requirements for verifying the accessibility of EPUB publications.
- [EPUB Annotations 3.4](https://w3c.github.io/epub-specs/epub34/annotations/) defines a profile of the [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) by specifying a subset of the properties allowed in this model, and adding properties deemed useful to satisfy the use cases. ***This document is new in 3.4 and is still in WD. It will be subject of a separate i18n self-review and horizontal review request.***

Note that EPUB Reading Systems 3.4 says, as part of the conformance requirements:

> It MUST honor all presentation logic expressed through the Package Document [EPUB-34] (e.g., the reading order, fallback chains, page progression direction and fixed layouts).

As for the EPUB Accessibility 1.2 document, it concentrates on accessibility requirements for EPUB Publications; in some sense, its relation to the other specification is a bit like the relationship of the WCAG Recommendations to HTML.

As a consequence, each check refers, primarily, to the the EPUB 3.4 specification itself; unless otherwise stated, the quote above covers the EPUB Reading Systems 3.4 and the EPUB Accessibility 1.2 documents’ checks as well.

---

# Short checklist

Using the [short i18n review checklist](https://w3c.github.io/i18n-drafts/techniques/shortchecklist) the following items are relevant for the EPUB specification:


1. _If the spec (or its implementation) contains any natural language text that will be read by a human (this includes error messages or other UI text, JSON strings, etc, etc)._
2. _If the spec (or its implementation) deals with time in any way that will be read by humans and/or crosses time zone boundaries._
3. _If the spec (or its implementation) defines markup._
4. _If the spec (or its implementation) deals with names, addresses, time & date formats, etc._
5. _If the spec (or its implementation) describes a format or data that is likely to need localization._
6. _If the spec (or its implementation) makes any reference to or relies on any cultural norms._

yielding the following detailed checklist items below.

---
# Detailed checklist

This checklist is extracted from the [i18n self-review checklist](https://w3c.github.io/bp-i18n-specdev/#ghChecklist), using the outcome of the short checklist above.


## Language
### Language basics
1. [x] <a class="self" href="#lang_basics_1">​</a>It should be possible to associate a language with any piece of natural language text that will be read by a user. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_decl">more</a>

    **EPUB 3.4 Check:** There are two settings:

    1. The XML `xml:lang` attribute is used for the package document and its enclosed (XML) elements, indicating the language for the metadata items (title, publishers, etc.). See [section on shared attributes in the spec](https://w3c.github.io/epub-specs/epub34/authoring/#attrdef-xml-lang). For those, the [`xml:lang` specification](https://www.w3.org/TR/REC-xml/#sec-lang-tag) applies.
    2. The separate [`dc:language` element](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage) specifies the _language of the publication_, which may control the search and categorization features, but also the user interface provided by the Reading System. This value is _not_ inherited by the content documents that must set the language locally (according to the HTML or SVG rules).

2. [x] <a class="self" href="#lang_basics_inline">​</a>Where possible, there should  be a way to label natural language changes in inline text. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_decl">more</a>

    **EPUB 3.4 Check:** The `xml:lang` attribute is applicable to all metadata elements that have a textual content.

3. [x] <a class="self" href="#lang_basics_meta">​</a>Consider whether it is useful to express the <a href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_meta">intended linguistic audience</a> of a resource, in addition to specifying the language used for <a href="https://w3c.github.io/bp-i18n-specdev/#sec_text_processing_lang">text processing</a>. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_decl">more</a>

    **EPUB 3.4 Check:** The package document includes the [`dc:language` element](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage): “specifies the language of the content of the EPUB Publication” (as opposed to the language for the metadata entries). This element is _REQUIRED_ in the package document. Note that the package document may contain [several `dc:language` elements](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage); this is used, e.g., for multi-language publications.

4. [x] <a class="self" href="#tp_lang_values">​</a>A language declaration that indicates the <a href="https://w3c.github.io/bp-i18n-specdev/#sec_text_processing_lang">text processing language</a> for a range of text must associate a single language value with a specific range of text. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_text_processing_lang">more</a>

    **EPUB 3.4 Check:** this is covered by the `xml:lang` attribute (a "range" of text being a single metadata element in this context).

5. [x] <a class="self" href="#lang_attribute_xml">​</a>Use the HTML <code class="kw" translate="no">lang</code> and XML <code class="kw" translate="no">xml:lang</code> language attributes where appropriate to identify the <a href="https://w3c.github.io/bp-i18n-specdev/#sec_text_processing_lang">text processing language</a>, rather than creating a new attribute or mechanism. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_attribute_xml">more</a>

    **EPUB 3.4 Check:** `xml:lang` is used when appropriate.

6. [x] <a class="self" href="#metadata_lang_values">​</a>It should be possible to associate a  metadata-type language declaration (which indicates the intended use of the resource rather than the language of a specific range of text)  with multiple language  values. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_meta">more</a>

    **EPUB 3.4 Check:** The package document may contain [several `dc:language` elements](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage); this may be used for multi-language publications (with the first `language` element considered to be the “primary” language).

7. [x] <a class="self" href="#metadata_not_lang">​</a>Attributes that express the language of external resources should not use the HTML <code class="kw" translate="no">lang</code> and XML <code class="kw" translate="no">xml:lang</code> language attributes, but should use a different attribute when they represent metadata (which indicates the intended use of the resource rather than the language of a specific range of text). <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_meta">more</a>

    **EPUB 3.4 Check:** See [specification of the `link` element](https://w3c.github.io/epub-specs/epub34/authoring/#sec-link-elem) which introduces the `hreflang` attribute when linking from the package document.

#### Defining language values
1. [X] <a class="self" href="#lang_use_bcp47">​</a>Values for language declarations must use BCP 47. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_values">more</a>

    **EPUB 3.4 Check:** The value of `xml:lang` is defined by the relevant section of the [XML ](https://www.w3.org/TR/2008/REC-xml-20081126/#sec-lang-tag) specification (referring to BCP47). The value of the [`dc:language`](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage) element is defined to be BCP47 by DCMI.

2. [X] <a class="self" href="#lang_bcp_not_rfc">​</a>Refer to BCP 47, not to RFC 5646. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#sec_lang_values">more</a>

    **EPUB 3.4 Check:** BCP47 is used.

3. [x] <a class="self" href="#lang_values_specificity">​</a>Be specific about what level of conformance you expect for language tags: BCP 47 defines two levels of conformance, "valid" and "well-formed".

    **EPUB 3.4 Check:** `dc:language` is specified to be well-formed per BCP47 by DCMI; this is [reinforced in the EPUB specification](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage). The [same is done for `xml:lang`](https://w3c.github.io/epub-specs/epub34/authoring/#attrdef-xml-lang)

4. [x] <a class="self" href="#lang_checking_well_formed">​</a>Specifications may require implementations to check if language tags are "valid", but in most circumstances should only require that the language tags be "well-formed".

    **EPUB 3.4 Check:** `dc:language` is specified to be well-formed per BCP47 by DCMI; this is [reinforced in the EPUB specification](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage). The [same is done for `xml:lang`](https://w3c.github.io/epub-specs/epub34/authoring/#attrdef-xml-lang)

5. [ ] <a class="self" href="#lang_values_valid">​</a>Specifications should require content and content authors to use "valid" language tags.

    **EPUB 3.4 Check (Negative):** `dc:language` is specified to be well-formed per BCP47 by DCMI; this is [reinforced in the EPUB specification](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage). There is no requirement to use "valid" language. See also [issue 1509](https://github.com/w3c/epub-specs/issues/1509) that details the reasons (mosly on the role of `epubcheck`).

6. [x] <a class="self" href="#lang_matching_bcp">​</a>Reference BCP47 for language tag matching.

    **EPUB 3.4 Check:** BCP47 is used.

### Declaring  language at the resource level
1. [x] <a class="self" href="#lang_whole_res">​</a>The specification should indicate how to define the default text-processing language for the resource as a whole. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_whole_res">more</a>

    **EPUB 3.4 Check:** For the metadata entries, the `xml:lang` processing model applies. For the publication as a whole, the package document _MUST_ include a valid [`dc:language`](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage) element.

2. [X] <a class="self" href="#lang_inherit">​</a>Content within the resource should inherit the language of the text-processing declared at the resource level, unless it is specifically overridden.

    **EPUB 3.4 Check:** This is the `xml:lang` processing model.

3. [X] <a class="self" href="#lang_tp_meta">​</a>Consider whether it is necessary to have separate declarations to indicate the text-processing language versus metadata about the expected use of the resource. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_tp_meta">more</a>

    **EPUB 3.4 Check:** This is achieved through the separation among the usage of the `xml:lang` attribute, the `dc:language` tag, and finally the language setting in the separate content documents.

4. [x] <a class="self" href="#lang_mixing">​</a>If there is only one language declaration for a resource, and it has more than one language tag as a value, it must be possible to identify the default text-processing language for the resource. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_tp_meta">more</a>

    **EPUB 3.4 Check:** n/a. The `xml:lang` attribute can only take a single value. For `dc:language`, in case several values are used, the first one is considered to be the "main". (See [spec text](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dclanguage).)

### Establishing the language of a content block
1. [x] <a class="self" href="#lang_block_inherit">​</a>By default, blocks of content should inherit any text-processing language set for the resource as a whole.   <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_block_inherit">more</a>

    **EPUB 3.4 Check:** n/a for the metadata values, except that the package level value of `xml:lang` can be overwritten if it is explicitly specified on an (XML) element.

2. [x] <a class="self" href="#lang_block_change">​</a>It should be possible to indicate a change in language for blocks of content where the language changes. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_block_change">more</a>

    **EPUB 3.4 Check:** `xml:lang` processing does that.

### Establishing the language of inline runs
1. [ ] <a class="self" href="#lang_inline_spans">​</a>It should be possible to indicate language for spans of inline text where the language changes. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#lang_inline_spans">more</a>

    **EPUB 3.4 Check (Negative):** The content of the relevant metadata items (title, authors, accessibility summary etc.) are defined as strings by DCMI or schema.org. The content is in UNICODE, which means that [bidi](https://www.unicode.org/reports/tr9/tr9-42.html) should be used, but no internal structure can be defined.

## Text direction

### Basic requirements
1. [x] <a class="self" href="#dir_paragraphs">​</a>It must be possible to indicate base direction for each individual paragraph-level item of natural language text that will be read by someone. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#dir_paragraphs">more</a>

    **EPUB 3.4 Check:**
    1. The top level element in the package document, as well as the elements with a text content, can use the [`dir` attribute](https://w3c.github.io/epub-specs/epub34/authoring/#attrdef-dir), with possible values of `ltr`, `rtl`, or `auto`.
    2. The [`spine` element](https://w3c.github.io/epub-specs/epub34/authoring/#sec-spine-elem), that lists the reading order of the content, has the optional [`page-progression-direction`](https://w3c.github.io/epub-specs/epub34/authoring/#attrdef-spine-page-progression-direction) attribute that sets the direction on the publication level (e.g., for the placement of the table of content by the Reading System or any other user interface feature).

2. [ ] <a class="self" href="#dir_inline">​</a>It must be possible to indicate base direction changes for embedded runs of inline bidirectional text for all natural language text that will be read by someone. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#dir_inline">more</a>

    **EPUB 3.4 Check (Negative):** The content of the relevant metadata items (title, authors, etc) are defined as strings by DCMI or schema.org. The content is in UNICODE, which means that [bidi](https://www.unicode.org/reports/tr9/tr9-42.html) should be used, but no internal structure can be defined.

3. [x] <a class="self" href="#dir_inline">​</a>Annotating right-to-left text must require the minimum amount of effort for people who work natively with right-to-left scripts. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#dir_reasonable">more</a>

    **EPUB 3.4 Check:** n/a. EPUB does not define any annotation behavior. The upcoming EPUB Annotation specification concentrates on annotation _exchange_ and not on user interface issues.

### Background information
1. [x] <a class="self" href="#bidi_lang">​</a>Do not assume that direction can be determined from language information. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_lang">more</a>

   **EPUB 3.4 Check:** this is covered by the [definition of the `dir` attribute](https://w3c.github.io/epub-specs/epub34/authoring/#attrdef-dir)

   **EPUB Reading Systems 3.4 Check:** this is covered by the [`dir` attribute processing](https://w3c.github.io/epub-specs/epub34/rs/#sec-pkg-doc-base-dir)

### Base direction values
1. [x] <a class="self" href="#bidi_values">​</a>Values for the default base direction should include left-to-right, right-to-left, and auto. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_values">more</a>

   **EPUB 3.4 Check:** this is covered by the [definition of the `dir` attribute](https://w3c.github.io/epub-specs/epub34/authoring/#sec-shared-attrs)

### Handling direction in markup

_The content of this section is not relevant for EPUB, insofar as the metadata in a package document is only a collection of strings, no markup is defined._

1. [x] <a class="self" href="#bidi_whole_res">​</a>The spec should  indicate how to define a default base direction for the resource as a whole, ie. set the overall base direction. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_whole_res">more</a>

   **EPUB 3.4 Check:** n/a.

2. [x] <a class="self" href="#bidi_res_default">​</a>The  default base direction, in the absence of other information, should be LTR. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_res_default">more</a>

   **EPUB 3.4 Check:** n/a.

3. [x] <a class="self" href="#bidi_block_change">​</a>The content author must be able to indicate parts of the text where the base direction changes. At the block level, this should be achieved using attributes or metadata, and should not rely on Unicode control characters.

   **EPUB 3.4 Check:** n/a.

4. [x] <a class="self" href="#bidi_block_auto">​</a>It must be possible to also set the direction for content fragments to <code class="kw" translate="no">auto</code>. This means that the base direction will be determined by examining the content itself.

   **EPUB 3.4 Check:** n/a.

5. [x] <a class="self" href="#bidi_block_para">​</a>If the overall base direction is set to <code class="kw" translate="no">auto</code> for plain text, the direction of content paragraphs should be determined on a paragraph by paragraph basis.

   **EPUB 3.4 Check:** n/a.

6. [x] <a class="self" href="#bidi_block_befaft">​</a>To indicate the sides of a block of text where relative to the start and end of its contained lines, you should use 'before' and 'after' (maybe block-start/block-end – the terminology is changing), rather than 'top' and 'bottom'.

   **EPUB 3.4 Check:** n/a.

7. [x] <a class="self" href="#bidi_inline_start_end">​</a>To indicate the start/end of a line  you should use 'start' and 'end' rather than 'left' and 'right'.

   **EPUB 3.4 Check:** n/a.

8. [x] <a class="self" href="#bidi_dedicated_attr">​</a>Provide dedicated attributes for control of base direction and bidirectional overrides; do not rely on the user applying style properties to arbitrary markup to achieve bidi control.

   **EPUB 3.4 Check:** n/a.

### Handling base direction for strings
1. [x] <a class="self" href="#bidi_strings_metadata">​</a>Provide metadata constructs that can be used to indicate the base direction of any natural language string. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>

    **EPUB 3.4 Check:** This is the role of the `dir` attribute.

2. [X] <a class="self" href="#bidi_strings_heuristics">​</a>Specify that consumers of strings should use  heuristics, preferably based on the Unicode Standard first-strong algorithm, to detect the base direction of a string except where metadata is provided. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>

    **EPUB 3.4 Check:** covered by the [`dir` attribute specification](https://w3c.github.io/epub-specs/epub34/authoring/#attrdef-dir)

    **EPUB 3.4 Reading System Check:** covered by the [`dir` attribute behavior](https://w3c.github.io/epub-specs/epub34/rs/#sec-pkg-doc-base-dir)

3. [x] <a class="self" href="#bidi_strings_default">​</a>Where possible, define a field to  indicate the default direction for all strings in a given resource or document. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>

    **EPUB 3.4 Check:** This is the role of the `dir` attribute.

4. [x] <a class="self" href="#bidi_strings_metadata_and_default">​</a>Do NOT assume that a creating a document-level default without the ability to change direction for any string is sufficient. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>

    **EPUB 3.4 Check:** The `dir` attribute can be set on all elements.

5. [x] <a class="self" href="#bidi_strings_script_tag">​</a>If metadata is not available due to legacy implementations and cannot otherwise be provided, specifications <em class="rfc2119" title="MAY">MAY</em> allow a base direction to be interpolated from available language metadata. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>

    **EPUB 3.4 Check:** n/a

6. [x] <a class="self" href="#bidi_strings_paired_controls">​</a>Specifications <em class="rfc2119" title="MUST NOT">MUST NOT</em> require the production or use of paired bidi controls. <a href="https://w3c.github.io/string-meta/#best-practices-recommendations-and-gaps">more</a>

    **EPUB 3.4 Check:** The specification does not go into these details.

### Setting base direction for inline or substring text

_There is no mechanism to set inline directionality in the metadata elements beyond what Unicode provides and beyond what can be set for the metadata item as a whole. All relevant elements have been defined by DCMI or schema.org, and this specification cannot change them by adding internal XML or HTML structures. [Bidi](https://www.unicode.org/reports/tr9/tr9-42.html) should be used relying on the UNICODE RLM/LRM marker characters._

1. [x] <a class="self" href="#bidi_inline_change">​</a>It must be possible to indicate spans of inline text where the base direction changes. If markup is available, this is the preferred method. Otherwise your specification must require that Unicode control characters are recognized by the receiving application, and correctly implemented.

    **EPUB 3.4 Check:** The reference is to the core BIDI, which covers this.

    **EPUB 3.4 Reading System Check:** The [processing behavior of `dir`](https://w3c.github.io/epub-specs/epub34/rs/#sec-pkg-doc-base-dir) specifies this.

2. [x] <a class="self" href="#bidi_inline_auto">​</a>It must be possible to also set the direction for a span to auto. This means that the base direction will be determined by examining the content itself. A typical approach here would be to set the direction based on the first strong directional character outside of any markup. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_inline_auto">more</a>

    **EPUB 3.4 Check:** n/a. There is no extra markup for the metadata items.

3. [x] <a class="self" href="#bidi_inline_rli">​</a>If users use Unicode bidirectional control characters, the isolating RLI/LRI/FSI with PDI characters must be supported by the application and recommended (rather than RLE/LRE with PDF) by the spec.

    **EPUB 3.4 Check:** The reference is to the core BIDI, which covers this.

    **EPUB 3.4 Reading System Check:** The [processing behavior of `dir`](https://w3c.github.io/epub-specs/epub34/rs/#sec-pkg-doc-base-dir) specifies this.

4. [x] <a class="self" href="#bidi_inline_rlm">​</a>Use of RLM/LRM should be appropriate, and expectations of what those controls can and cannot do should be clear in the spec. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#bidi_inline_rlm">more</a>

    **EPUB 3.4 Check:** The reference is to the core BIDI, which covers this.

    **EPUB 3.4 Reading System Check:** The [processing behavior of `dir`](https://w3c.github.io/epub-specs/epub34/rs/#sec-pkg-doc-base-dir) specifies this.

5. [x] <a class="self" href="#bidi_inline_dedicated_attr">​</a>For markup, provide dedicated attributes for control of base direction and bidirectional overrides; do not rely on the user applying style properties to arbitrary markup to achieve bidi control.

    **EPUB 3.4 Check:** This is the role of the `dir` attribute, but only on the full metadata item.

6. [x] <a class="self" href="#bidi_inline_all_elems">​</a>For markup, allow bidi attributes on all inline elements in markup that contain text.

    **EPUB 3.4 Check:** This is the role of the `dir` attribute, but only on the full metadata item.

7. [x] <a class="self" href="#bidi_inline_embed">​</a>For markup, provide attributes that allow the user to (a) create an embedded base direction or (b) override the bidirectional algorithm altogether; the attribute should allow the user to set the direction to LTR or RTL or the aforementioned Auto in either of these two scenarios.

    **EPUB 3.4 Check:**  This is the role of the `dir` attribute, but only on the full metadata item.

## Referencing the Unicode Standard
1. [x] <a class="self" href="#char_unicoderef_do">​</a>Since specifications in general need both a definition for their characters and the semantics associated with these characters, specifications <em class="rfc2119" title="SHOULD">SHOULD</em> include a reference to the Unicode Standard, whether or not they include a reference to ISO/IEC 10646. <a href="https://www.w3.org/TR/charmod/#C062">more</a>

    **EPUB 3.4 Check:** the reference is: “The Unicode Standard. Unicode Consortium. URL: https://www.unicode.org/versions/latest/ ”

3. [x] <a class="self" href="#char_unicoderef_generic">​</a>A generic reference to the Unicode Standard <em class="rfc2119" title="MUST">MUST</em> be made if it is desired that characters allocated after a specification is published are usable with that specification. A specific reference to the Unicode Standard <em class="rfc2119" title="MAY">MAY</em> be included to ensure that functionality depending on a particular version is available and will not change over time. <a href="https://www.w3.org/TR/charmod/#C063">more</a>

    **EPUB 3.4 Check:** see above.

4. [x] <a class="self" href="#char_unicoderef_latest">​</a>All generic references to the Unicode Standard <em class="rfc2119" title="MUST">MUST</em> refer to the latest version of the Unicode Standard available at the date of publication of the containing specification. <a href="https://www.w3.org/TR/charmod/#C064">more</a>

    **EPUB 3.4 Check:** the reference above is the _only_ reference in the spec.

5. [x] <a class="self" href="#char_unicoderef_10646">​</a>All generic references to ISO/IEC 10646 <em class="rfc2119" title="MUST">MUST</em> refer to the latest version of ISO/IEC 10646 available at the date of publication of the containing specification. <a href="https://www.w3.org/TR/charmod/#C065">more</a>

    **EPUB 3.4 Check:** the reference above is the _only_ reference in the spec.


## Markup & syntax
### Defining elements and attributes
1. [x] <a class="self" href="#markup_attributes">​</a>Do not define attribute values that will contain user readable content. Use elements for such content.  <a href="https://www.w3.org/TR/xml-i18n-bp/#DevAttributes">more</a>

    **EPUB 3.4 Check:** not such attribute is defined.

2. [x] <a class="self" href="#markup_attributes_fallback">​</a>If you do define attribute values containing user readable content, provide a means to indicate directional and language information for that text separately from the text contained in the element.

    **EPUB 3.4 Check:** n/a

3. [x] <a class="self" href="#markup_span">​</a>Provide a way for authors to annotate arbitrary inline content using a <code class="kw" translate="no">span</code>-like element or construct.  <a href="https://www.w3.org/TR/xml-i18n-bp/#DevSpan">more</a>

    **EPUB 3.4 Check:** For metadata items that may have translations and/or alternate script representation, the specification provides a way to repeat the content in different languages and scripts using the `refines` mechanism, see [example in the spec](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dccreator).

### Defining identifiers
1. [x] <a class="self" href="#identifier_case">​</a>Identifiers should be case-sensitive.

    **EPUB 3.4 Check:** the relevant portion of the spec is based on xml, which is case-sensitive.

### Working with plain text
1. [x] <a class="self" href="#plain_avoid">​</a>Avoid natural language text in elements that only allow for plain text and in attribute values.

    **EPUB 3.4 Check:** this approach is followed in the spec.

2. [ ] <a class="self" href="#plain_span">​</a>Provide a span-like element that can be used for any text content to apply information needed for internationalization. <a class="local" href="https://w3c.github.io/bp-i18n-specdev/#plain_span">more</a>

    **EPUB 3.4 Check (Negative):** All textual content metadata are defined by DCMI, and EPUB cannot add extra internal structure.

## Locales, date and time values, and locally affected formats
### Working with locale-affected values

1. [x] <a class="self" href="#loc_neutral_neutral">​</a>When defining data formats, use locale-neutral serialization forms.

    **EPUB 3.4 Check:** n/a.

### Working with time

**Check for all:** EPUB includes the `dc:date` and `dcterms:modified` elements (also defined by DCMI). Here are the document extracts for their usage:

- `dc:date` is “_RECOMMENDED_ that the date string conform to [ISO8601], particularly the subset expressed in W3C Date and Time Formats [DateTime], as such strings are both human and machine readable” (see the section on [the dc:date element](hhttps://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dcdate)).
- `dcterms:modified`: ”The metadata section MUST contain exactly one dcterms:modified property [dcterms] containing the last modification date. The value of this property MUST be an [iso8601-1] complete representation of a date and time of day matching the extended format: YYYY-MM-DDThh:mm:ssZ” (see the section on the [last modified date](https://w3c.github.io/epub-specs/epub34/authoring/#sec-metadata-last-modified))


1. [x] <a class="self" href="#loc_time_preCE">​</a>When defining calendar and date systems, be sure to allow for dates prior to the common era, or at least define handling of dates outside the most common range.
2. [x] <a class="self" href="#loc_time_utc">​</a>When defining time or date data types, ensure that the time zone or relationship to UTC is always defined.
3. [x] <a class="self" href="#loc_time_floating">​</a>Provide a health warning for conversion of time or date data types that are "floating" to/from incremental types, referring as necessary to the <a href="https://www.w3.org/TR/timezone/"><cite>Time Zones</cite> WG Note</a>.  <a href="https://www.w3.org/TR/timezone/">more</a>
4. [x] <a class="self" href="#loc_time_leapsec">​</a>Allow for leap seconds in date and time data types.  <a href="https://w3c.github.io/bp-i18n-specdev/#loc_time_leapsec">more</a>
5. [x] <a class="self" href="#loc_time_consistency">​</a>Use consistent terminology when discussing date and time values. Use 'floating' time for time zone independent values.
6. [x] <a class="self" href="#loc_time_zone_offset">​</a>Keep separate the definition of time zone from time zone offset.
7. [x] <a class="self" href="#loc_time_zone_ids">​</a>Use IANA time zone IDs to identify time zones. Do not use offsets or LTO as a proxy for time zone.
8. [x] <a class="self" href="#loc_time_zone_field">​</a>Use a separate field to identify time zone.
9. [x] <a class="self" href="#loc_time_week">​</a>When defining rules for a "week", allow for culturally specific rules to be applied.  <a href="https://w3c.github.io/bp-i18n-specdev/#loc_time_week">more</a>
10. [x] <a class="self" href="#loc_time_week_number">​</a>When defining rules for week number of year, allow for culturally specific rules to be applied.
11. [x] <a class="self" href="#loc_time_13">​</a>When non-Gregorian calendars are permitted, note that the "month" field can go to 13 (undecimber).

### Working with personal names

These all relate to the `dc:creator` and `dc:contributor` elements, as defined by [DCMI](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#section-3).

1. [X] <a class="self" href="#loc_names_given_family">​</a>Check whether you really need to store or access given name and family name separately.  <a href="https://www.w3.org/International/questions/qa-personal-names#singlefield">more</a>

    **EPUB 3.4 Check:** The specification does not require separate name and family names.

3. [X] <a class="self" href="#loc_names_limits">​</a>Avoid placing limits on the length of names, or if you do, make allowance for long strings.  <a href="https://www.w3.org/International/questions/qa-personal-names#singlefield">more</a>

    **EPUB 3.4 Check:** There is no limit.

5. [X] <a class="self" href="#loc_names_first_last">​</a>Try to avoid using the labels 'first name' and 'last name' in non-localized contexts.  <a href="https://www.w3.org/International/questions/qa-personal-names#splitting">more</a>

    **EPUB 3.4 Check:** No such labels are used.

6. [X] <a class="self" href="#loc_names_extra_fields">​</a>Consider whether it would make sense to have one or more extra fields, in addition to the full name field, where users can provide part(s) of their name that you need to use for a specific purpose.  <a href="https://www.w3.org/International/questions/qa-personal-names#splitting">more</a>

    **EPUB 3.4 Check:** This is provided by the [`refines` mechanism](https://w3c.github.io/epub-specs/epub34/authoring/#sec-opf-dccreator) combined with the [`role` property](https://w3c.github.io/epub-specs/epub34/authoring/#role).

8. [X] <a class="self" href="#loc_names_how_contact">​</a>Allow for users to be asked separately how they would like you be addressed when someone contacts them.  <a href="https://www.w3.org/International/questions/qa-personal-names#splitting">more</a>

    **EPUB 3.4 Check:** n/a.

10. [x] <a class="self" href="#loc_names_relevant_info">​</a>If parts of a person's name are captured separately, ensure that the separate items can capture all relevant information.  <a href="https://www.w3.org/International/questions/qa-personal-names#splitting">more</a>

    **EPUB 3.4 Check:** n/a.

11. [x] <a class="self" href="#loc_names_algorithms">​</a>Be careful about assumptions built into algorithms that pull out the parts of a name automatically.  <a href="https://www.w3.org/International/questions/qa-personal-names#splitting">more</a>

    **EPUB 3.4 Check:** n/a.

12. [x] <a class="self" href="#loc_names_initials">​</a>Don't assume that a single letter name is an initial.  <a href="https://www.w3.org/International/questions/qa-personal-names#splitting">more</a>

    **EPUB 3.4 Check:** n/a.

13. [x] <a class="self" href="#loc_names_famname_reqd">​</a>Don't require that people supply a family name.  <a href="https://www.w3.org/International/questions/qa-personal-names#splitting">more</a>

    **EPUB 3.4 Check:** n/a.

14. [x] <a class="self" href="#loc_names_punctuation">​</a>Don't forget to allow people to use punctuation such as hyphens, apostrophes, etc. in names.  <a href="https://www.w3.org/International/questions/qa-personal-names#otherthings">more</a>

    **EPUB 3.4 Check:** n/a.

15. [x] <a class="self" href="#loc_names_uppercase">​</a>Don't require names to be entered all in upper case.  <a href="https://www.w3.org/International/questions/qa-personal-names#otherthings">more</a>

    **EPUB 3.4 Check:** n/a.

16. [x] <a class="self" href="#loc_names_spaces">​</a>Allow the user to enter a name with spaces.  <a href="https://www.w3.org/International/questions/qa-personal-names#otherthings">more</a>

    **EPUB 3.4 Check:** n/a.

17. [x] <a class="self" href="#loc_names_same_names">​</a>Don't assume that members of the same family will share the same family name.  <a href="https://www.w3.org/International/questions/qa-personal-names#otherthings">more</a>

    **EPUB 3.4 Check:** n/a.

18. [x] <a class="self" href="#loc_names_nee">​</a>It may be better for a form to ask for 'Previous name' rather than 'Maiden name' or 'née'.  <a href="https://www.w3.org/International/questions/qa-personal-names#otherthings">more</a>

    **EPUB 3.4 Check:** n/a.

19. [x] <a class="self" href="#loc_names_latin_native">​</a>You may want to store the name in both Latin and native scripts, in which case you probably need to ask the user to submit their name in both native script and Latin-only form, as separate items.  <a href="https://www.w3.org/International/questions/qa-personal-names#encoding">more</a>

    **EPUB 3.4 Check:** n/a.

<style
   type="text/css">
.markdown-body code {
   padding: 0;
}
</style>
