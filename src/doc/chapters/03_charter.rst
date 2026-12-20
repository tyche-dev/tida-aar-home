
.. _chapter-charter:

Annex A: starting draft of a charter (text A)
=============================================

This is a starting draft, version 0.2, in the section order of the FG-TIDA working group charter template. If the
plenary adopts text A, the proponents rework it with the chair and co-chair and submit it to the Co-Chairs before
the third meeting.

Group information
-----------------

.. list-table::
    :header-rows: 1
    :widths: 38 62

    * - Field
      - Content
    * - Working group name and acronym
      - Accountability and Attribution After an Agent Has Acted (AAR); number to be assigned by the Co-Chairs
    * - FG-TIDA theme(s) covered
      - FG-TIDA/themes#1
    * - Chair(s) / co-chairs
      - To be appointed, on a call by the Co-Chairs. No person is named here before agreeing to serve
    * - Editor(s) of the main deliverables
      - To be agreed by the group. The editor of FG-TIDA-INCUBATION-002, Anton Sokolov (Tyche Institute MTÜ), is
        available for D1. From 13 January 2027, Oleh Vasylenko (Management Company Elixir LLC) is available to review
        D1 in writing and is open to co-editing it, subject to a separate agreement on the scope of that participation
        and on a working format entirely in writing, through pull requests, issues and the mailing list
    * - Mailing list
      - To be assigned by the FG-TIDA Secretariat
    * - Repository and issue tracker
      - To be created if the group is formed. Until then the base text stays in the repository it was submitted
        from, https://github.com/tyche-dev/tida-aar-req, and the discussion on https://github.com/FG-TIDA/themes/issues/1
    * - Charter status and version
      - Starting draft, version 0.2

Background and problem statement
--------------------------------

Agents act across services and organizational boundaries. When one of their acts is questioned later, the party
asking was usually not present. What that party can establish depends on what was recorded when the act happened and
on the properties of that record. FG-TIDA/themes#1 cites evaluation work in which, where agents took unsanctioned
actions, establishing what had happened "required an investigation rather than a lookup" (10 August 2026). The
question comes later, but the record has to be made when the agent acts.

Goals
-----

1. State what an action-time record must be able to carry, and what properties every carried claim needs, so that a
   party who was not present can establish which execution performed an act, under whose delegated authority, within
   what declared scope, and that the record is unaltered.
2. Keep these as requirements that formats and protocols can be assessed against, including formats that do not yet
   exist.
3. Keep the interfaces with WG1, WG2 and WG8 explicit, so that each group refers to the others and none restates
   them.

Scope and non-goals
-------------------

In scope, as in FG-TIDA-INCUBATION-002:

* what an action-time record must be able to carry about the act;
* the rejection classes a relying party reports (R1–R4);
* the properties of carried claims (R5–R7);
* absence and silence;
* lineage from representation to action;
* identity continuity and effective state (R8);
* cases mapped to the requirements they test.

Non-goals:

* The group will not define encodings, schemas, field names, media types, protocols or test vectors.
* The group will not say how a relying party reaches a rejection class, nor how an execution, an identity, a state or
  a derivation relation is named.
* The group will not replace logging and audit practice, and it will make no determination of legal liability.
* What a decision on a single action is, and what its outcome means, are addressed by FG-TIDA WG2.
* The grant of authority, its provenance (FG-TIDA/themes#5) and the control plane are addressed by FG-TIDA WG8, if
  the plenary confirms that group.
* Attestation mechanisms are addressed by FG-TIDA WG1.

Programme of work and deliverables
----------------------------------

.. list-table::
    :header-rows: 1
    :widths: 6 26 44 24

    * - #
      - Deliverable
      - Short description
      - Input documents
    * - 1
      - Record-side requirements (D1)
      - One consolidated text of R1–R8, the lineage requirements and the absence states, each clause under its
        author's name. The group sets the document type.
      - FG-TIDA-INCUBATION-002; FG-TIDA/themes#1
    * - 2
      - Cases (D2)
      - A mapping of cases to the requirements they test. D2 sets no pass or fail vectors.
      - FG-TIDA-INCUBATION-002; use cases of the WG0 register that have this topic as lead target

Milestones
----------

The milestones are those of the :ref:`proposed timetable <section-timetable>`.

Coordination, dependencies and liaisons
---------------------------------------

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Group / organization
      - Coordination or dependency
    * - FG-TIDA WG0
      - Use cases with this topic as lead target, as cases for D2; terminology.
    * - FG-TIDA WG1
      - Whether a third party can later check a decision or an act: that check rests on attestation results and on
        tamper-evidence that a party unrelated to the producer can verify (R7.3).
    * - FG-TIDA WG2
      - The record that carries a decision, and the statement that no decision was taken. WG2 says what a decision
        is; this group says what the record that carries it must meet.
    * - FG-TIDA WG8, if confirmed
      - Records of what the control plane changed and when; a reference to the provenance of authority.
    * - ITU-T Study Group 17
      - The work complements SG17 work without duplicating it; questions of overlap go to the FG-TIDA Co-Chairs and
        the SG17 Chair, under clause 2 of the Terms of Reference. The group sets requirements on what an action-time
        record must be able to carry; for the accountability manifest, intent verification and accountability-chain
        integrity, it refers to the work of Question 16/17 on XSTR.aam and does not duplicate it. In developing D1,
        the group also takes into account the proposals on XSTR.aam submitted to Question 16/17 (SG17-C801 and
        SG17-C901) on the verification of decision records in the context of the manifest and on matching those
        records with evidence of the external outcome of the action.
    * - Bodies that specify formats
      - Encodings and profiles for carried claims are specified elsewhere. The group follows that work and assigns no
        body exclusive responsibility for future formats.

Working methods
---------------

Text is developed by pull request in the group's repository and recorded in the TIDA DataTracker. Every clause of D1
stands under its author's name. Open questions carried from FG-TIDA/themes#1 stay listed with the positions recorded
under them.

Success criteria and conclusion
-------------------------------

The working group will have completed its chartered work when D1 and D2 are agreed by the group and submitted to the
FG-TIDA plenary.

Revision history
----------------

.. list-table::
    :header-rows: 1
    :widths: 15 25 60

    * - Version
      - Date
      - Change
    * - 0.1
      - 19 December 2026
      - Starting draft, built from the charter drafted for theme 1 in the themes repository (pull request 46,
        version 0.5) and from FG-TIDA-INCUBATION-002.
    * - 0.2
      - 21 December 2026
      - Two coordination sentences on SG17 Question 16/17 and XSTR.aam, and an offer to review D1; proposed by Oleh
        Vasylenko.
