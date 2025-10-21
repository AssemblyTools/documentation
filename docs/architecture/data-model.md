# Data Model

This document is intended as a high-level structural overview rather than a complete field-level data model, e.g. individuals (Persons) are referenced as members or proposers in the diagrams for clarity, but the precise user/person schema and fields are intentionally left out here and will be refined once requirements are finalized.

```mermaid
---
title: Motions within an event
---
erDiagram
    ORGANISATION {
      string name
    }
    BOARD {
      PERSON[] officers
    }
    ORGANISATION ||--|| BOARD: "managed by"

    EVENT {
      string title
    }
    ORGANISATION ||--o{ EVENT: "assigned to"

    UNIT {
      string name
      PERSON[] members
    }
    EVENT ||--o{ UNIT: "organizes Persons in"

    MOTION_SETTINGS {
      UNIT motion_commission
      datetime motionDeadline
      datetime amendmentDeadline
    }
    EVENT ||--o| MOTION_SETTINGS: "accepts motions"

    MOTION {
      string title
      string body
      PERSON[] proposers
      PERSON representative
    }
    EVENT ||--o{ MOTION: "submitted to"
    MOTION ||--o{ UNIT_MOTION_SETTINGS: "requirements"

    UNIT_MOTION_SETTINGS {
      number requiredSupport
      boolean individualProposers
    }
    UNIT ||--o| UNIT_MOTION_SETTINGS: "allowed to submit motions"

    AMENDMENT {
      string body
      PERSON[] proposers
      PERSON representative
    }
    MOTION ||--o{ AMENDMENT: "might be changed by"
    AMENDMENT ||--o{ UNIT_MOTION_SETTINGS: "requirements"

    AGENDA {}
    EVENT ||--o{ AGENDA: "is structured by"

    AGENDA_ITEM {}
    AGENDA ||--o{ AGENDA_ITEM: "contains"
    MOTION |o--o{ AGENDA_ITEM: "is assigned to"

```

## Organisation

The system is organized around `Organisations`. An `Organisation` represents an autonomous group, e.g. a political party chapter, an association, or any unit that manages its own events and rules.
Each `Organisation` is governed by a `Board` (a collection of officers) who have administrative rights over that `Organisation`, including the ability to create and manage `Events`.

## Event

`Events` are the primary containers for assemblies, meetings, or other occasions where Motions and Amendments are proposed, discussed, and decided.
`Events` are intentionally separated from `Organisations` in terms of permissions: although an `Organisation` owns `Events`, each `Event` maintains its own configuration and rights model and is therefore largely self-contained.

Within an `Event` people are grouped into `Units`.
`Units` are flexible collections that represent roles or groups relevant to the `Event`'s processes, e.g. "all delegates", "all voting members", "assembly chair", "motion commission".
`Units` provide the building blocks for defining who may propose motions, support them, and is allowed to make final decisions.

## Motion

When an `Event` accepts Motions, it is extended with Motion-related settings. Those settings contain the relevant relevant deadlines (for motions or amendments), which `Unit` serves as the motion committee and other settings that effect all `Motions` and `Amendments` within the `Event`.

The core element to submit `Motions` and `Amendments` is one or more `UnitMotionSettings` that map a `Unit` to a concrete proposer's right. `UnitMotionSettings` contain the policies that determine whether a motion can be submitted directly, or whether it requires a minimum number of supporters from the relevant `Unit` before it can be formally submitted and flags such as whether proposers must be listed individually.
Note that the same `Unit` may have multiple `UnitMotionSettings` attached in different contexts. For example, a `Unit` comprised of representatives may have one setting for acting as a board of a subordinate association and another setting for acting on behalf of the assembly of the same subordinate association. Each `UnitMotionSetting` represents a distinct proposer's right and its rules.

`Motions` and `Amendments` can be created independently of an `Event` (e.g., in a draft stage before the Events's submission window opens). When a `Motion` or `Amendment` transitions from draft to the support collection phase, the author must select which `UnitMotionSettings` (i.e., which proposer's right) applies to their submission. That choice determines whether the motion requires multiple Persons to be proposed and, if so, how many and from which `Unit` those co-proposers must come.

## Agenda

The `Event` also contains an `Agenda`, which organizes `AgendaItems` (the concrete points on the meeting's agenda). A `Motion` may be assigned to an `AgendaItem` and, within that item, motions can be ordered. The ordering and any justification for ordering are stored alongside the `Agenda` so that the final sequence of motions is reproducible and auditable.
