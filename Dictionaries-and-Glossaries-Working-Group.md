* [Overview](#overview)
* [Charter](#charter)
* [Status](#status)
  * [Current](#current)
  * [Future Milestones](#future-milestones)
  * [Adoption Readiness Roadmap](#adoption-readiness-roadmap)
* [Documents/Activities](#documentsactivities)
  * [Draft](#draft)
  * [Use Cases](#use-cases)
  * [Markup Discussions](#markup-discussions)
  * [Sample Dictionary Entries (HTML5 Markup)](#sample-dictionary-entries-html5-markup)
  * [Sample Dictionary Entries (Raw)](#sample-dictionary-entries-raw)
  * [Proposed Additional Use Cases](#proposed-additional-use-cases)
* [Meetings](#meetings)
  * [Teleconferences](#teleconferences)
  * [Face-to-Face Meetings](#face-to-face-meetings)
* [Members](#members)
  * [Chairs](#chairs)
  * [Working Group](#working-group)
  * [Participate](#participate)
* [Contact](#contact)
  * [General](#general)
  * [Reporting Issues](#reporting-issues)

## Overview ##
Dictionaries, glossaries, thesauri, and similar works are ubiquitous published resources that users expect to have available in the EPUB3 ecosystem. The primary use of a dictionary or glossary from a user point of view is the ability to search for a term and quickly retrieve its definition or translation. Currently, EPUB has no mechanism for an author to mark up the needed semantic information to enable such reading system search features, making it impossible to publish a dictionary in EPUB that serves its primary purpose. While EPUB-based reading systems often bundle dictionaries with devices and offer a word lookup feature, this is achieved by storing the dictionary in a proprietary format and essentially treating it as part of the reading system software, rather than an independent publication.

The project seeks to define a declarative mechanism for the representation of dictionaries and glossaries in EPUB Publications.

## Charter ##
The Dictionaries and Glossaries working group is operating under a [charter](http://idpf.org/charters/2012/dictionaries/)
granted by the IDPF membership.

## Status ##
### Current ###
The EPUB Dictionaries and Glossaries specification is currently a Proposed Specifications. Membership review is ongoing.

### Future Milestones ###
The next, and final, projected milestone is publication of a Recommended Specification in the Fall of 2015.

### Adoption Readiness Roadmap ###
An [adoption readiness roadmap](https://drive.google.com/open?id=1dHZO7tuz5AiWMHL88krLycJng7Cwbx6-9n66iRoTmPA) is available for review.

## Documents/Activities ##

### Draft ###

[Spec Draft](https://docs.google.com/document/d/1WMUgQemtNrPCueEmPHD7GQ1ORRMnxUYSHaZjyQCcdCY/edit#)

### Use Cases ###

  * [Use Case Prioritization Spreadsheet](https://docs.google.com/spreadsheet/ccc?key=0AgaNbXmzpYW1dHdmRFZCelBWb3VWMVVzMDlpX1dLckE)
  * [Simple List of Use Cases by Priority Group](https://github.com/IDPF/epub-revision/blob/wiki/DictionaryUseCasesByPriority.md)

### Markup Discussions ###

  * [Minimum Semantic Expression List (from June 3rd F2F meeting)](https://github.com/IDPF/epub-revision/blob/wiki/DictionariesMinimumSemanticExpression.md)
  * [Pseudomarkup Sandbox](https://github.com/IDPF/epub-revision/blob/wiki/DictionariesPseudomarkup.md)
  * [HTML5 Markup](https://github.com/IDPF/epub-revision/blob/wiki/DictionariesMarkup.md)
  * [Proposal for Additional Miscellaneous Semantics](https://docs.google.com/document/d/11_YI_UIdxvnmtvMybQba8ZWIwATQwo2da6NSswngzxI/edit)
  * [XML Markup for Dictionary Search Index](https://github.com/IDPF/epub-revision/blob/wiki/DictionaryIndex.md)
  * [Package Metadata for Dictionaries/Glossaries](https://docs.google.com/document/d/1xEe7uE0DDMD3vojUhkXrTFvgCRihbCkh_J9nbSH_SNA/edit)

### Sample Dictionary Entries (HTML5 Markup) ###

  * [English (MW)](https://github.com/IDPF/epub-revision/blob/wiki/DictionaryHTML5Sandbox.md)
  * [English-German (PONS): "colour"](https://github.com/IDPF/epub-revision/blob/wiki/ColourPONS.md)
  * [English-German (PONS): "go"](https://github.com/IDPF/epub-revision/blob/wiki/go.md)
  * [French-English (MW)](https://github.com/IDPF/epub-revision/blob/wiki/BilingualDictionaryMarkup.md)

### Sample Dictionary Entries (Raw) ###

  * [English (ODE)](https://github.com/IDPF/epub-revision/blob/wiki/DictionaryExampleEnglishODE.md)
  * [Japanese (Super Daijirin)](https://github.com/IDPF/epub-revision/blob/wiki/DictionaryExampleJapanese.md)
  * [French-English (MW)](https://github.com/IDPF/epub-revision/blob/wiki/DictionaryExampleFrenchMW.md)

### Proposed Additional Use Cases ###

  * To find a CJK ideographic character without knowing that character, Japanese users need text-entry search allowing input of one or more of the following:
    1. the number of strokes used to write the character
    1. [radicals](http://en.wikipedia.org/wiki/Radical_(Chinese_character))
    1. [hiragana](http://en.wikipedia.org/wiki/Hiragana) readings ([kun yomi](http://en.wikipedia.org/wiki/Kun%27yomi#Kun.27yomi_.28Japanese_reading.29), or pronunciation of the character based on a native Japanese word),
    1. [katakana](http://en.wikipedia.org/wiki/Katakana) readings ([on yomi](http://en.wikipedia.org/wiki/Kun%27yomi#On.27yomi_.28Chinese_reading.29), or pronunciation based on the character's Chinese sound at time it was originally borrowed into Japanese)

Any additional use cases members wish to propose for consideration should be added / linked to here.

## Meetings ##
### Teleconferences ###
Teleconference calls are no longer being held.

[Archived meeting minutes](https://drive.google.com/open?id=0B9g8D2Y-6aPLfnpMVVBPU3B1UWNfWG1rdmZGTHpwM2N1REVwSDRfc2NNdHF4SHhWN2RVU2M) are available.

### Face-to-Face Meetings ###

* New York, USA - June 3, 2012 - [Minutes](https://docs.google.com/document/d/1d4HNg3ckN-Hqk0EtAOuPLrG7f2SnIYDEFMD6fn68F_8/edit)

## Members ##
### Chairs ###
* Jeff Alexander (Intangible Press)
* Romain Deltour (DAISY) (from August 2013)
* Dan Hughes (Liguori Publications) (until August 2012)

### Working Group ###
* Jeff Alexander (Intangible Press)
* Dan Hughes (Liguori Publications)
* Erin McKean (Invited Expert)
* Karen Broome (Sony Electronics)
* Yasuo Kida (Apple Inc.)
* Romain Deltour (DAISY)
* Luc Audrain (Hachette Livre)
* Clément Wehrung (Gutenberg Technology)
* Rubino Saccoccio (Invited Expert, Zanichelli)
* Alonso Gabino (Larousse)
* Bill Kasdorf (Apex CoVantage)
* MURATA Makoto (JEPA)
* Alex Brown (Harper Collins)
* Robert Bolick (Invited Expert)
* Neetu Kalu (Thomson Digital)
* Ori Idan (Helicon Technologies)
* Wolfgang Schindler (PONS)
* David Ream (LevTech)


### Participate ###
Anyone who belongs to a member organization of the IDPF may join the Working Group. For information on joining the IDPF, please refer to idpf.org.

Now that work on the specification has completed, new members are not being accepted.

## Contact ##
### General ###
Please direct general inquiries about the working group, such as how to join, to Markus Gylling (markus@idpf.org).

For general questions about the specification, such as how to create content that conforms to it, please use the [IDPF forums](http://www.idpf.org/forums/).

### Reporting Issues ###
The working group's preferred method for reporting bugs in the specification is the [github issue tracker](https://github.com/IDPF/epub-revision/issues).

IDPF members may also raise issues on the EPUB working group's [mailing list](https://groups.google.com/forum/#!forum/epub-working-group). Please use the prefix "[DICT]" at the start of your email subject line.