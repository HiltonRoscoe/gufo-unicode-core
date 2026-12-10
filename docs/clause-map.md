# Clause-to-phase map

The Unicode Standard, Version 18.0.0 (South San Francisco, 2026. ISBN 978-1-936213-36-8).
The pin is the core-spec HTML for chapter 2, General Structure, and chapter 3, Conformance:
`references/chapter-2.html` and `references/chapter-3.html`.
The authoritative text of this version is that HTML.
No corrigendum or erratum dated after Version 18.0.0 is pinned.
`markup:amends` is not used.
Chapters of the same publication other than 2 and 3 are not leaves of this claim.
The version landing page and the undated `latest` URL are not the pin.

The clause map is written before the classes in `ontology/character-model.ttl`.
Every leaf of this pin is phase P1, the character-model module.
The spine declares no domain class.

## Reference rows

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine. `http://purl.org/nemo/gufo#` |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith stay in `https://hiltonroscoe.com/ns/gufo/markup#` |
| grove, xdm, xpath-functions, serialization | Not used | Chapters 2 and 3 do not use them. Not imported. Their classes are not declared. |
| This publication | Host | `unicode:unicodeStandard` is `markup:NormativePublication` and `markup:HostSpecification`. It defines `unicode:characterModel`. |
| UAX #9 | T2 citation | Cited as Version 18.0 of UAX #9. gufo-uax9 models revision 52, 2026-09-01. `ontology/references.ttl`. Not an import. |
| UAX #15 normalization forms | T2 alignment | Same four forms. Cited as Version 18.0 of UAX #15. Modeled edition is revision 58, 2026-08-12. `unicode:NormalizationForm markup:alignsWith` the UAX #15 class. Not a subclass. Not an import. |
| UAX #29 | T2 citation | Cited as Version 18.0 of UAX #29. gufo-uax29 models revision 49, 2026-09-01. Not an import. |
| UAX #31 | T2 citation | The core names Unicode Identifier and Pattern Syntax. gufo-uax31 models revision 45, 2026-09-01, under the title Unicode Identifiers and Syntax. Not an import. |
| UAX #41 | T2 citation | Cited as Version 18.0 of UAX #41. gufo-uax41 models revision 38, 2026-10-01. Not an import. |
| UAX #11, #14, #24, #34, #38, #42, #44, #45, #50, #53, #57, #60 | T4 citation | Part of Version 18.0 by section 3.2.11. No ontology is imported. `gufo-uax44` has no ontology. |
| Unicode Character Database | T4 citation | `unicode:unicodeCharacterDatabase`. Property tables, blocks, and case tables are not enumerated. |
| ISO/IEC 10646 | T4 citation | Synchronization is named. No dated edition is in the pin. Not `markup:amends`. Not an import. |
| RFC 3629 | Not used | Chapters 2 and 3 define UTF-8 themselves and do not name RFC 3629. |

## Phase

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/character-model.ttl`, `ontology/character-model-abox.ttl`, `ontology/alignment.ttl` | Every leaf below |

Openings of sections 2.4, 2.5, and 3.9 are leaves. Each opening states a definition, and the extractor keeps that opening on the parent because the parent has children.

| Clause | Heading | Status | Addressed by, or rationale |
|---|---|---|---|
| `2.1.1` | 2.1.1 Basic Text Processes | recorded | Section 2.1.1 names roles of text handling in passing. It does not define a code point, an encoding form, or a conformance clause. Those definitions are in sections 2.4, 2.5, and 3.2. This module adds no class for a text process, because the section fixes no resulting state. |
| `2.1.2` | 2.1.2 Text Elements, Characters, and Text Processes | recorded | Section 2.1.2 distinguishes text elements, characters, and text processes in prose. The abstract character and the code point are encoded from sections 2.4 and 3.4. This section adds no further class. |
| `2.1.3` | 2.1.3 Text Processes and Encoding | recorded | Section 2.1.3 discusses encoding as part of text handling. The forms and schemes are encoded from sections 2.5, 2.6, 3.9, and 3.10. This section states no additional class. |
| `2.2.1` | 2.2.1 Universality | encoded | unicode:DesignPrinciple |
| `2.2.2` | 2.2.2 Efficiency | encoded | unicode:DesignPrinciple |
| `2.2.3` | 2.2.3 Characters, Not Glyphs | encoded | unicode:DesignPrinciple |
| `2.2.4` | 2.2.4 Semantics | encoded | unicode:DesignPrinciple |
| `2.2.5` | 2.2.5 Plain Text | encoded | unicode:DesignPrinciple |
| `2.2.6` | 2.2.6 Logical Order | encoded | unicode:DesignPrinciple |
| `2.2.7` | 2.2.7 Unification | encoded | unicode:DesignPrinciple |
| `2.2.8` | 2.2.8 Dynamic Composition | encoded | unicode:DesignPrinciple |
| `2.2.9` | 2.2.9 Stability | encoded | unicode:DesignPrinciple |
| `2.2.10` | 2.2.10 Convertibility | encoded | unicode:DesignPrinciple |
| `2.3.1` | 2.3.1 Compatibility Variants | encoded | unicode:CompatibilityCharacter |
| `2.3.2` | 2.3.2 Compatibility Decomposable Characters | recorded | Section 2.3.2 is the set of characters that have a compatibility decomposition. unicode:CompatibilityCharacter covers the compatibility characters of section 2.3.1, and unicode:compatibilityDecomposition names the mapping kind. The pairs are the character database for Version 18.0.0, which is cited and not imported, so the pairs are not listed. |
| `2.4-opening` | 2.4 opening: codespace, code point, abstract character, and encoded character | encoded | unicode:CodePoint, unicode:AbstractCharacter, unicode:EncodedCharacter |
| `2.4.1` | 2.4.1 Types of Code Points | encoded | unicode:CodePoint |
| `2.5-opening` | 2.5 opening: three encoding forms | encoded | unicode:EncodingForm |
| `2.5.1` | 2.5.1 UTF-32 | recorded | Section 2.5.1 describes the UTF-32 bit layout. unicode:utf32Form names the form. The bit-pattern table is a positional mapping, and OWL 2 DL has no constructor for that table, so the table is not restated. |
| `2.5.2` | 2.5.2 UTF-16 | recorded | Section 2.5.2 describes the UTF-16 bit layout, including surrogate pairs. unicode:utf16Form names the form, and surrogate code points are unicode:SurrogateCodePoint. The bit-pattern table is not restated. |
| `2.5.3` | 2.5.3 UTF-8 | recorded | Section 2.5.3 describes the UTF-8 byte patterns. unicode:utf8Form names the form. The byte-pattern table is not restated. |
| `2.6` | 2.6 Encoding Schemes | encoded | unicode:EncodingScheme |
| `2.7` | 2.7 Unicode Strings | encoded | unicode:UnicodeString |
| `2.8.1` | 2.8.1 Planes | encoded | unicode:Plane |
| `2.8.2` | 2.8.2 Allocation Areas and Blocks | recorded | Section 2.8.2 says allocation areas are not a normative notion and points at Blocks.txt for block names. unicode:Block is the class used from section 3.4. The names and bounds are the character database, which is cited and not imported, so they are not enumerated. |
| `2.8.3` | 2.8.3 Assignment of Code Points | encoded | unicode:EncodedCharacter |
| `2.9.1` | 2.9.1 Plane 0 (BMP) | encoded | unicode:Plane |
| `2.9.2` | 2.9.2 Plane 1 (SMP) | encoded | unicode:Plane |
| `2.9.3` | 2.9.3 Plane 2 (SIP) | encoded | unicode:Plane |
| `2.9.4` | 2.9.4 Plane 3 (TIP) | encoded | unicode:Plane |
| `2.9.5` | 2.9.5 Other Planes | encoded | unicode:Plane |
| `2.10` | 2.10 Writing Direction | recorded | Section 2.10 defers writing direction to UAX #9. That annex is the individual unicode:uax9. gufo-uax9 models UAX #9 revision 52, dated 2026-09-01, which is not the edition string Version 18.0 of UAX #9, so this module does not import it and does not restate the bidirectional algorithm. The requirement to follow that algorithm is unicode:c12. |
| `2.11.1` | 2.11.1 Sequence of Base Characters and Combining Characters | encoded | unicode:CombiningCharacterSequence |
| `2.11.2` | 2.11.2 Multiple Combining Characters | recorded | Section 2.11.2 describes more than one combining mark on a base. The sequence shape is unicode:CombiningCharacterSequence. The canonical order of the marks is the ordering algorithm in section 3.11.5, which reads combining classes from the character database. OWL 2 DL cannot state that order. |
| `2.11.3` | 2.11.3 Ligated Multiple Base Characters | recorded | Section 2.11.3 describes ligation of more than one base as a rendering effect. It does not give the encoded characters a second identity. No class is added for a ligature glyph. |
| `2.11.4` | 2.11.4 Exhibiting Nonspacing Marks in Isolation | recorded | Section 2.11.4 describes exhibiting a nonspacing mark by itself. That is rendering advice. The character remains unicode:CombiningCharacter. |
| `2.11.5` | 2.11.5 “Characters” and Grapheme Clusters | recorded | Section 2.11.5 separates a user-perceived character from an encoded character. Grapheme cluster boundaries are UAX #29 revision 49, cited as unicode:uax29 and not imported. Membership uses the character-database property Grapheme_Base. The clusters are not enumerated. |
| `2.12.1` | 2.12.1 Normalization | encoded | unicode:NormalizationForm |
| `2.12.2` | 2.12.2 Decompositions | recorded | Section 2.12.2 describes decomposition mappings. The two kinds are unicode:canonicalDecomposition and unicode:compatibilityDecomposition. The pairs are the character database, cited and not imported, so they are not listed. |
| `2.12.3` | 2.12.3 Non-decomposition of Certain Diacritics | recorded | Section 2.12.3 names diacritics that do not decompose. Which characters those are is a character-database fact. They are not listed. |
| `2.13.1` | 2.13.1 Special Noncharacter Code Points | encoded | unicode:NoncharacterCodePoint |
| `2.13.2` | 2.13.2 Byte Order Mark (BOM) | encoded | unicode:uFEFF |
| `2.13.3` | 2.13.3 Layout and Format Control Characters | encoded | unicode:FormatCodePoint |
| `2.13.4` | 2.13.4 The Replacement Character | encoded | unicode:uFFFD |
| `2.13.5` | 2.13.5 Control Codes | encoded | unicode:ControlCodePoint |
| `2.14.1` | 2.14.1 Characteristics of Conformant Implementations | encoded | unicode:ConformanceClause |
| `2.14.2` | 2.14.2 Unacceptable Behavior | encoded | unicode:ConformanceClause |
| `2.14.3` | 2.14.3 Acceptable Behavior | encoded | unicode:ConformanceClause |
| `2.14.4` | 2.14.4 Supported Subsets | encoded | unicode:ConformanceClause |
| `3.1.1` | 3.1.1 Stability | recorded | Section 3.1.1 points at the Unicode stability policies. Those policies are a separate document and are not part of this pin. The policy list is not turned into classes. |
| `3.1.2` | 3.1.2 Version Numbering | encoded | unicode:unicodeStandard |
| `3.1.3` | 3.1.3 Errata and Corrigenda | recorded | Section 3.1.3 describes errata and corrigenda. No corrigendum dated after Version 18.0.0 is pinned. markup:amends is not used. |
| `3.1.4` | 3.1.4 References to the Unicode Standard | encoded | unicode:unicodeStandard |
| `3.1.5` | 3.1.5 Precision in Version Citation | encoded | unicode:unicodeStandard |
| `3.1.6` | 3.1.6 References to Unicode Character Properties | recorded | Section 3.1.6 states how to refer to character properties. The alias table is the character database, cited as unicode:unicodeCharacterDatabase and not imported. Property names are not enumerated. |
| `3.1.7` | 3.1.7 References to Unicode Algorithms | encoded | unicode:c18 |
| `3.2.1` | 3.2.1 Code Points Unassigned to Abstract Characters | encoded | unicode:c1, unicode:c2, unicode:c3 |
| `3.2.2` | 3.2.2 Interpretation | encoded | unicode:c4, unicode:c5 |
| `3.2.3` | 3.2.3 Modification | encoded | unicode:c6, unicode:c7 |
| `3.2.4` | 3.2.4 Character Encoding Forms | encoded | unicode:c8, unicode:c9, unicode:c10, unicode:IllFormedSequence |
| `3.2.5` | 3.2.5 Character Encoding Schemes | encoded | unicode:c11 |
| `3.2.6` | 3.2.6 Bidirectional Text | encoded | unicode:c12 |
| `3.2.7` | 3.2.7 Normalization Forms | encoded | unicode:c13, unicode:c14, unicode:c15 |
| `3.2.8` | 3.2.8 Normative References | encoded | unicode:c16, unicode:c17 |
| `3.2.9` | 3.2.9 Unicode Algorithms | encoded | unicode:c18, unicode:c19 |
| `3.2.10` | 3.2.10 Default Casing Algorithms | encoded | unicode:c20 |
| `3.2.11` | 3.2.11 Unicode Standard Annexes | encoded | unicode:incorporates |
| `3.3.1` | 3.3.1 Definitions | encoded | unicode:ConformanceClause |
| `3.3.2` | 3.3.2 Character Identity and Semantics | encoded | unicode:AbstractCharacter |
| `3.4` | 3.4 Characters and Encoding | encoded | unicode:CodePoint, unicode:AbstractCharacter, unicode:EncodedCharacter, unicode:Block |
| `3.5.1` | 3.5.1 Types of Properties | encoded | unicode:CharacterProperty |
| `3.5.2` | 3.5.2 Property Values | recorded | Section 3.5.2 describes property values. unicode:CharacterProperty is the class. The value assignments for Version 18.0.0 are the character database and are not listed. |
| `3.5.3` | 3.5.3 Default Property Values | recorded | Section 3.5.3 describes default property values. The defaults are the character database and are not listed. |
| `3.5.4` | 3.5.4 Classification of Properties by Their Values | recorded | Section 3.5.4 describes grouping properties by their values. The groups are the character database and UAX #44. gufo-uax44 has no ontology, so the row is a citation of unicode:uax44 and the groups are not copied. |
| `3.5.5` | 3.5.5 Property Status | encoded | unicode:PropertyStatus |
| `3.5.6` | 3.5.6 Context Dependence | recorded | Section 3.5.6 describes properties whose values depend on context. Which properties those are is the character database. The section does not name one context class that covers every case. |
| `3.5.7` | 3.5.7 Stability of Properties | recorded | Section 3.5.7 discusses stability of property values. The commitments are the stability policy, which is not part of this pin. |
| `3.5.8` | 3.5.8 Simple and Derived Properties | recorded | Section 3.5.8 distinguishes simple and derived properties. Which properties are derived is the character database. The catalog is not imported and the properties are not listed. |
| `3.5.9` | 3.5.9 Property Aliases | recorded | Section 3.5.9 describes property aliases. PropertyAliases.txt in the character database is the definitive list. The aliases are not copied. |
| `3.5.10` | 3.5.10 Private Use | encoded | unicode:PrivateUseCodePoint |
| `3.6.1` | 3.6.1 Combining Character Sequences | encoded | unicode:CombiningCharacterSequence |
| `3.6.2` | 3.6.2 Variation Sequences | encoded | unicode:VariationSequence |
| `3.6.3` | 3.6.3 Grapheme Clusters | recorded | Section 3.6.3 defines a grapheme base by Grapheme_Base and by the Hangul syllable block, and it defers boundaries to UAX #29. That property is the character database. UAX #29 revision 49 is cited as unicode:uax29 and not imported. |
| `3.6.4` | 3.6.4 Application of Combining Marks | recorded | Section 3.6.4 describes applying combining marks when rendering. The sequence is unicode:CombiningCharacterSequence. The rendering steps are not a second class. |
| `3.7.1` | 3.7.1 Compatibility Decomposition | encoded | unicode:compatibilityDecomposition |
| `3.7.2` | 3.7.2 Canonical Decomposition | encoded | unicode:canonicalDecomposition |
| `3.8` | 3.8 Surrogates | encoded | unicode:SurrogateCodePoint |
| `3.9-opening` | 3.9 opening: scalar value and code unit | encoded | unicode:UnicodeScalarValue, unicode:CodeUnit |
| `3.9.1` | 3.9.1 UTF-32 | recorded | Section 3.9.1 states the UTF-32 bit mapping. unicode:utf32Form names the form. The mapping table is a positional bit rule, and OWL 2 DL has no constructor for that table, so the table is not restated. |
| `3.9.2` | 3.9.2 UTF-16 | recorded | Section 3.9.2 states the UTF-16 bit mapping, including surrogate pairs. unicode:utf16Form names the form and unicode:SurrogateCodePoint names the surrogate code points. The mapping table is not restated. |
| `3.9.3` | 3.9.3 UTF-8 | recorded | Section 3.9.3 states the UTF-8 byte patterns. unicode:utf8Form names the form. The byte table is not restated. UTF-8 is defined here; RFC 3629 is not named in this pin and is not cited. |
| `3.9.4` | 3.9.4 Encoding Form Conversion | recorded | Section 3.9.4 defines conversion between encoding forms, including the maximal subpart of an ill-formed subsequence. The scan is an offset walk over the bit tables. OWL 2 DL cannot state that walk. The requirement not to emit an ill-formed sequence is unicode:c9, and the error condition is unicode:IllFormedSequence. |
| `3.9.5` | 3.9.5 Constraints on Conversion Processes | recorded | Section 3.9.5 constrains conversion. The constraints are the same offset walk as section 3.9.4 and are not restated as class axioms. unicode:c8, unicode:c9, and unicode:c10 are the conformance requirements. |
| `3.9.6` | 3.9.6 U+FFFD Substitution of Maximal Subparts | recorded | Section 3.9.6 describes substitution of U+FFFD for a maximal subpart. unicode:uFFFD is the replacement character. Which bytes form one maximal subpart is the scan in section 3.9.4, which is not a class axiom. |
| `3.10` | 3.10 Unicode Encoding Schemes | encoded | unicode:EncodingScheme |
| `3.11.1` | 3.11.1 Normalization Stability | recorded | Section 3.11.1 discusses which normalization forms stay stable. It does not add a fifth form. The four forms are unicode:NormalizationForm. The stability policy is not part of this pin. |
| `3.11.2` | 3.11.2 Combining Classes | recorded | Section 3.11.2 describes combining classes. The numeric class of each character is the character database and the numbers are not listed. A starter, class zero, is unicode:Starter. |
| `3.11.3` | 3.11.3 Specification of Unicode Normalization Forms | recorded | Section 3.11.3 specifies the normalization algorithm and defers the conformance test to UAX #15. The core cites Version 18.0 of UAX #15, while gufo-uax15-norm models revision 58 dated 2026-08-12, so the annex is not imported. The algorithm reads decomposition mappings from the character database. The four forms are unicode:NormalizationForm. |
| `3.11.4` | 3.11.4 Starters | encoded | unicode:Starter |
| `3.11.5` | 3.11.5 Canonical Ordering Algorithm | recorded | Section 3.11.5 is the canonical ordering algorithm. It sorts combining marks by combining class. OWL 2 DL cannot state that sort. The classes are the character database. |
| `3.11.6` | 3.11.6 Canonical Composition Algorithm | recorded | Section 3.11.6 is the canonical composition algorithm. It uses composition exclusions and the character database. Those tables are not imported, and the algorithm is not a class axiom. |
| `3.11.7` | 3.11.7 Definition of Normalization Forms | encoded | unicode:NormalizationForm |
| `3.12.1` | 3.12.1 Definitions | recorded | Section 3.12.1 defines conjoining jamo. The jamo repertoire and the syllable-block arithmetic are tables and numeric formulas. OWL 2 DL has no constructor for that arithmetic, and the characters are not listed. |
| `3.12.2` | 3.12.2 Hangul Syllable Decomposition | recorded | Section 3.12.2 is the Hangul syllable decomposition formula. It is integer arithmetic on syllable code points and is not restated as a class axiom. |
| `3.12.3` | 3.12.3 Hangul Syllable Composition | recorded | Section 3.12.3 is the Hangul syllable composition formula. It is the inverse arithmetic of section 3.12.2 and is not restated as a class axiom. |
| `3.12.4` | 3.12.4 Hangul Syllable Name Generation | recorded | Section 3.12.4 builds a Hangul syllable name from jamo short names. The name table is the character database. The generator is not a class axiom. |
| `3.12.5` | 3.12.5 Sample Code for Hangul Algorithms | recorded | Section 3.12.5 is sample code for the Hangul algorithms. The code is not an ontology class. |
| `3.13.1` | 3.13.1 Definitions | recorded | Section 3.13.1 defines case terms. The case mapping tables are the character database and are not listed. unicode:c20 is the requirement to follow section 3.13. |
| `3.13.2` | 3.13.2 Default Case Conversion | recorded | Section 3.13.2 is default case conversion. It reads the case tables in the character database. The steps are not class axioms. |
| `3.13.3` | 3.13.3 Default Case Folding | recorded | Section 3.13.3 is default case folding. It reads the case-folding table in the character database. The steps are not class axioms. |
| `3.13.4` | 3.13.4 Default Case Detection | recorded | Section 3.13.4 is default case detection. It reads the case tables in the character database. The steps are not class axioms. |
| `3.13.5` | 3.13.5 Default Caseless Matching | recorded | Section 3.13.5 is default caseless matching. It uses the folding table in the character database. The steps are not class axioms. |

A `recorded` row names the expressivity limit or the cited document that holds the table. Requirement sentences are not closed by a stock phrase. The pinned HTML uses lowercase wording, so `ontology/provisions.tsv` has no RFC 2119 rows.

Competency questions are `cq/foundational-cq.ttl` and `cq/character-model-cq.ttl`. A negative is an inconsistency probe or an asserted `owl:disjointWith`.

