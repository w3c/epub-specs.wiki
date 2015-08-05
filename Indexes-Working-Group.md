* [Overview](#overview)
* [Charter](#charter)
* [Status](#status)
  * [Current](#current)
  * [Future Milestones](#future-milestones)
  * [Adoption Readiness Roadmap](#adoption-readiness-roadmap)
* [Documents/Activities](#documentsactivities)
  * [Preliminary](#preliminary)
  * [Comment Period](#comment-period)
  * [References](#references)
  * [Use Case Parking Lot](#use-case-parking-lot)
    * [Generic cross-references](#generic-cross-references)
* [Meetings](#meetings)
  * [Teleconferences](#teleconferences)
* [Members](#members)
  * [Chairs](#chairs)
  * [Working Group](#working-group)
  * [Participate](#participate)
* [Contact](#contact)
  * [General](#general)
  * [Reporting Issues](#reporting-issues)

## Overview ##
Indexes are specialized navigational and supplemental information tools that offer readers an interaction with content that is enhanced, more powerful, and more specific than simple search. Users will expect to have indexes available in the EPUB3 ecosystem and accessible as easily as search. Publishers of EPUB3 content wish to make this data available to users, to allow them to explore book contents beyond what search results reveal.

The project seeks to define a declarative mechanism for the representation of indexes in EPUB Publications.

## Charter ##
The Indexes working group is operating under a [charter](http://idpf.org/charters/2012/indexes/)
granted by the IDPF membership.

The charter was developed from an initial proposal from the [American Society for Indexing (ASI), 12 Oct 2011](http://dl.dropbox.com/u/2248375/IDPF%20Index%20functionality%20in%20ePub.pdf).

## Status ##
### Current ###
The EPUB Indexes specification is currently a Proposed Specifications. Membership review is ongoing.

### Future Milestones ###
The next, and final, projected milestone is publication of a Recommended Specification in the Fall of 2015.

### Adoption Readiness Roadmap ###
An [adoption readiness roadmap](https://drive.google.com/open?id=1mhd8fjp9M2DVMjgGrubHEIeiOUvnRSnx5OfXo_q5okw) is available for review.

## Documents/Activities ##
This section contains links to in-progress or interim documents.

### Preliminary ###
* [Working list of terms/definitions that will become part of deliverable](IndexesTerminology.md)
* [Use case prioritization spreadsheet](https://docs.google.com/spreadsheet/ccc?key=0Aq6qpIrc9ksVdE9jZzhEV25pelNZQnNRZDZ2cnJ5NVE)
* ~~[Working list of atomic structural components needed](IndexesAtomicElements.md) (NOTE: This document does not yet reflect changes in the Working list of terms/definitions; may be out of date)~~
* [Indexes pseudo-markup sandbox](https://docs.google.com/document/d/1kPAOPLQm1qK_goEPBIOzG6cRmFbsCBCmnGNHqKtMXvY/edit)
* [Pseudocode sample 1 - Legal index](IndexesSamplePseudocode1.md)
* [Pseudocode sample 2 - Simple/basic index](IndexesSamplePseudocode2.md)
* [Alternate generic ref sample](IndexesAltGenericRef.md)
* [HTML5 markup (draft)](https://docs.google.com/document/d/1iepAbA8NEntrnJGWd9y0zKazmiZsfSUidyuxSL10f0M/edit)
* [File set metadata](IndexesFilesets.md)

### Comment period ###
* [Initial draft of spec released for comment, 3/15/13](https://docs.google.com/document/d/1_-4yyEIJeze8xUCbT7SU1r5Queyd6SZK63bJ540SVJ0/edit?usp=sharing)
* [Compiled comments to draft of spec, 3/15 - 4/15 2013](https://docs.google.com/spreadsheet/ccc?key=0Ai2WrHb2keg5dFY1Rk8wdjc0YlFuZDN1R1pKeFZDS3c&usp=sharing)
* [Revised draft of spec, with comments incorporated](https://docs.google.com/document/d/1Fss743etKDXBFlHBDhzvFP27IEbUad0mLCCGK2h2ayY/edit?usp=sharing) (working)

### References ###
* [Overview of EPUB 3.0 spec](http://idpf.org/epub/30/spec/epub30-overview.html)
* [Full EPUB 3.0 spec](http://idpf.org/epub/30/spec/epub30-publications.html)
* [Links to indexes of various types](IndexesListOfSamples.md)

### Use Case Parking Lot ###

This section will contain brief descriptions of additional use cases arising during the Working Group's efforts.  These should be kept to a minimum since the Charter has been accepted and is an official IDPF document.

#### Generic cross-references ####

The following use case grew out of our discussions about the different types of cross-reference:

The end user encounters what we're calling a generic cross-reference target in the index, for example:

> shade gardens, 25-26, 78; see also names of specific (shade plants)

Because the "see also" reference is to a **category** of terms rather than to a single particular term, clicking the actionable phrase (shade plants) would bring up a list of all the terms that have "shade plants" as their semantic.content.type (e.g. hosta, Jacob's ladder, etc.) and the person could then choose which term they wanted to go to in the index.

It's optional, of course; if the publisher doesn't want to enable actionable generic cross-references then the phrase "shade plants" would simply appear as plain text, and the end user would manually look up the names of individual shade plants elsewhere in the index.  That's how it works in text indexes currently; we were envisioning this as a chance to capitalize on e-reader / interactive features to make generic cross-references easier (less manual) to follow.

## Meetings ##
### Teleconferences ###
Teleconference calls are no longer being held.

[Archived meeting minutes](https://drive.google.com/open?id=0B9g8D2Y-6aPLfnRwbFJJUVh1Y2x2ckNtTjE5RVQyR3dvRm5YZzZIeTdWdUxaRGgxbkVwNjA) are available.

## Members ##
### Chairs ###
* David Ream, American Society for Indexing
* Michele Combs, American Society for Indexing

### Working Group ###

* David Ream (Leverage Technologies, ASI)
* Michele Combs (Carpe Indexum, ASI)
* Glenda Browne (Australia & New Zealand Society of Indexers)
* Mary Russell (Australia & New Zealand Society of Indexers)
* Karen Broome (Sony Electronics)
* Romain Deltour (DAISY)
* Bill Kasdorf (Apex CoVantage)
* Luc Audrain (Hachette Livre)
* MURATA Makoto (JEPA)
* Jean Kaplansky (Aptara)
* Scott Prentice (Leximation)
* Robert Bolick
* Nicolas Echallier (Nordcompo Multimedia)
* Tzviya Siegman (John Wiley & Sons)
* Peter Sorotkin
* Yasuo Kita (Apple)
* King-Wai Chow (ASTRI)
* Matt Haas (Pearson)

### Participate ###
Anyone who belongs to a member organization of the IDPF may join the Working Group. For information on joining the IDPF, please refer to idpf.org.

Now that work on the specification has completed, new members are not being accepted.

## Contact ##
### General ###
Please direct general inquiries about the working group, such as how to join, to Markus Gylling (markus@idpf.org).

For general questions about the specification, such as how to create content that conforms to it, please use the [IDPF forums](http://www.idpf.org/forums/).

### Reporting Issues ###
The working group's preferred method for reporting bugs in the specification is the [github issue tracker](https://github.com/IDPF/epub-revision/issues).

IDPF members may also raise issues on the EPUB working group's [mailing list](https://groups.google.com/forum/#!forum/epub-working-group). Please use the prefix "[IDX]" at the start of your email subject line.