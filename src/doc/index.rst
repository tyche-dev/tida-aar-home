
.. raw:: latex

    \pagestyle{plain}
    \thispagestyle{plain}
    %% Suppress all TOC entries for the overview chapter (sections, subsections,
    %% Copyright addcontentsline) — restored just before \sphinxtableofcontents
    %% so chapters from Introduction onward appear in the TOC normally.
    \let\osiaorigaddcontentsline\addcontentsline
    \renewcommand{\addcontentsline}[3]{}

.. _chapter-overview:

A Home for Records and Accountability After an Agent Has Acted
==============================================================

.. only:: html

    **Proposal for the decision left open in Paris, with a draft charter (AAR-HOME)**

.. raw:: latex

    \begin{center}\textbf{Proposal for the decision left open in Paris, with a draft charter (AAR-HOME)}\end{center}

Abstract
--------

The first FG-TIDA meeting left one decision open: which group does the work on records and accountability after an
agent has acted. The Dispatch Committee found it the largest topic without a charter. The WG2 charter and the
charter proposed for WG8 both place it outside their scope and name it in their coordination tables. This
contribution asks the second meeting to decide where the work goes and offers 3 draft decision texts: a new group
created provisionally, or the work sent to WG8 or to WG2, where the receiving group decides whether to take it. A
starting draft of a charter (:ref:`Annex A <chapter-charter>`) and wording suggested to the receiving group
(:ref:`Annex B <chapter-amendments>`) are attached. In all 3, FG-TIDA-INCUBATION-002 (AAR-REQ) is the base text.

History
-------

.. list-table::
    :header-rows: 1
    :widths: 10 26 18 14 32

    * - Version
      - Document
      - Approval
      - Focus Group
      - Working Group
    * - 0.1
      - AAR-HOME: proposal on the home of the record-side work
      - —
      - TIDA
      - Incubation (proposed)
    * - 0.2
      - Co-signer added; the preference for text A marked as the editor's own
      - —
      - TIDA
      - Incubation (proposed)
    * - 0.3
      - Second co-signer added, who also prefers text A; SG17 coordination and an offer to review D1 in the annexes
      - —
      - TIDA
      - Incubation (proposed)
    * - 0.4
      - Third co-signer added, with no firm preference among the 3 texts; the SG17 coordination sentence also in Annex B
      - —
      - TIDA
      - Incubation (proposed)

To access this Document as a PDF, open the published documentation site in your web
browser and click the PDF download link, or navigate directly to
https://tyche-dev.github.io/tida-aar-home/specification.pdf.

Authors
-------

.. list-table::
    :header-rows: 1
    :widths: 30 40 30

    * - Name
      - Affiliation
      - Contact
    * - Anton Sokolov
      - Tyche Institute MTÜ, Estonia
      - GitHub @tyche-dev
    * - Xinghua Zhao (co-signer)
      - Independent expert
      - GitHub @zhaoxinghua09-cell
    * - Oleh Vasylenko (co-signer; originating proposer of FG-TIDA/themes#1)
      - Management Company Elixir LLC, Ukraine
      - GitHub @OlehVasylenko2000
    * - Michael Barbosa (co-signer; contributor to FG-TIDA-INCUBATION-002, open question 12)
      - DEUSPROOF (REDGROUND BLOCKCHAIN LLC)
      - GitHub @Abracadabrastartup

Anton Sokolov wrote this proposal and is the editor of FG-TIDA-INCUBATION-002. Xinghua Zhao, a co-author of that item,
Oleh Vasylenko, the originating proposer of FG-TIDA/themes#1, and Michael Barbosa, a contributor to that item, co-sign
it. The other co-authors of that item are invited to co-sign; names are added only with each person's agreement.

Keywords
--------

Agentic AI; accountability; attribution; action-time record; working group charter; dispatch; incubation.

.. raw:: latex

    \newpage
    \osiacenternextsection

Foreword
--------

Agentic AI systems now act as autonomous entities capable of reasoning, planning, and
executing tasks across services, infrastructures, and organizational boundaries. This
fundamentally changes the nature of identity in digital systems: identity is no longer
limited to human users and static machine instances but must also encompass autonomous,
dynamic, and goal-oriented agents. And identity alone is insufficient — the core question
extends beyond "what an entity is" to "whether, and under what conditions, that entity
should be trusted to act".

The Focus Group on Trust and Identity for humans and agentic AI (FG-TIDA) addresses trust
management and interoperable digital identity infrastructure for humans and for agentic AI,
supporting the development of secure, trustworthy digital ecosystems in which humans and
agentic AI can safely interact and collaborate.

FG-TIDA was established under Recommendation ITU-T A.7 (Focus groups: Establishment and
working procedures), with ITU-T Study Group 17 as its parent group. Further details are
available in the group's terms of reference.

For more news and updates about the TIDA Community, including its supporter organizations,
please refer to the community's published resources.

.. raw:: latex

    \osiacenternextsection

Note
----

This document is a contribution to the second FG-TIDA meeting (Geneva, 26–27 January 2027). It proposes how to take
a decision on the structure of the Focus Group; it adds no requirement text. It is not adopted Focus Group text. The
passages it quotes are listed with their sources in the :ref:`references <chapter-references>`.

.. Intellectual Property Rights — section commented out. To restore it, remove the
   leading ".." and the indentation below, and re-add a ".. raw:: latex" block with
   "\osiacenternextsection" before the heading (to centre it on the PDF).

   Intellectual Property Rights
   ----------------------------

   ITU draws attention to the possibility that the practice or implementation of this
   Recommendation may involve the use of a claimed Intellectual Property Right. ITU takes no
   position concerning the evidence, validity or applicability of claimed Intellectual Property
   Rights, whether asserted by ITU members or others outside of the Recommendation development
   process.

   As of the date of approval of this Recommendation, ITU had not received notice of intellectual
   property, protected by patents/software copyrights, which may be required to implement this
   Recommendation. However, implementers are cautioned that this may not represent the latest
   information and are therefore strongly urged to consult the appropriate ITU-T databases
   available via the ITU-T website at http://www.itu.int/ITU-T/ipr/.
   Implementers should also be aware that the organization that originated the technically
   equivalent document listed in the Bibliography may have received notices of intellectual
   property required for the implementation of this Recommendation.

.. raw:: latex

    %% Copyright notice commented out. To restore, uncomment the lines below.
    %% \vspace{4em}
    %% \begin{center}\textcopyright{} ITU 2024\end{center}
    %%
    %% \medskip
    %% All rights reserved. No part of this publication may be reproduced, by any means whatsoever, without the
    %% prior written permission of ITU.

    %% Restore \addcontentsline so the TOC below (and Chapter 1 onward) populate.
    \let\addcontentsline\osiaorigaddcontentsline
    \sphinxtableofcontents
    \osiamainmatter

.. toctree::
    :maxdepth: 3
    :numbered:
    :hidden:

    chapters/01_decision
    chapters/02_options
    chapters/03_charter
    chapters/04_amendments
    chapters/07_references
