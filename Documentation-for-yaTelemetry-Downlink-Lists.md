_At the moment this is just a proposed page, so don't take it seriously!_

# Introduction

**yaTelemetry** is the Virtual AGC program that displays telemetry downlinked from the Block II AGC.  The LM AGC has 6 types of "downlists", emitted periodically at different phases of the flight, while the CM AGC AGC has 5 types of downlists.  Each downlist contains up to 200 data items, but the items on the downlists vary somewhat on a mission-by-mission basis.  Or more accurately, on an AGC software+version basis.  For example, LUMINARY 069 may not have quite the same downlist specifications as LUMINARY 099.

To accurately display the telemetry, **yaTelemetry** therefore needs (for each AGC software version), a list of the data items appearing on each downlist, their precision (single word, double word), their scaling, and the format (integer, floating point, octal, ...) in which they should be displayed.

Unfortunately, there is not a convenient Apollo-era document which simply lists all of the required information for easy consultation.  Instead, the information is spread out through the _Guidance System Operations Plan_ documents (Section 2: Data Links) &mdash; of which we have only a handful, rather than one for each mission &mdash; and the AGC software source code.  

Therefore, to obtain the needed information for any given item in any given downlist for any given mission is a fairly-complex process of inference, in which several different sources need to be consulted, and pragmatic and aesthetic choices need to be made based on the information supplied by those references.  This is highly error-prone, and is resistant to independent verification unless full disclosure is made of all references and reasoning used.

The purpose of this wiki entry is to supply those references and that reasoning.  The organization is as follows:

* Top-level headings:  AGC software + version, such as "Luminary099" or "Comanche055".
* Second-level headings:  Title and "ID" of the downlist, such as "CM Entry/Update (ID=77776)".
* Third-level headings:  Word offset within the downlist, from 0 up to 199.  (Within the GSOP documents, these would be words 1a, 1b, ..., 200a, 200b.)

TBD

