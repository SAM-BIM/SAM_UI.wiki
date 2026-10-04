# User Libraries and Builder

> **The repository user guide is the maintained source of truth for this workflow.**
> Full guide: [SAM-User-Libraries-and-Builder-User-Guide.md](https://github.com/SAM-BIM/SAM_UI/blob/sow/2026-Q3/documentation/user-guides/SAM-User-Libraries-and-Builder-User-Guide.md)
> (`documentation/user-guides/SAM-User-Libraries-and-Builder-User-Guide.md` in the SAM_UI repository). This page is only a short orientation; if the two differ, the repository guide is right.

## My library

**My library** keeps the glazing systems and opaque constructions you create, so you can reuse them in other models and in later sessions. Open it from the Thermal performance panel with **My library…** (under *Sources*). It has two tabs:

- **Glazing systems** – your saved glazing systems (*My glazing systems*): rename, remove, or open in the Builder.
- **Constructions** – your saved opaque constructions (*My constructions*): rename or remove.

**Remove** archives an item; it is not deleted, and models already using it keep their own copy. There is no Restore command.

## Glazing System Builder

The Builder edits a temporary draft; nothing is saved or applied until you choose to.

| You start from | Save button |
|---|---|
| **Create new…** or **New system based on this…** | **Save as predefined** (adds a new system to My glazing systems) |
| **Open in Builder…** on a saved system | **Save as new** (keeps the original) or **Save and replace *name*** (saves the result as a new definition and archives the one you opened) |

Frame choices: **None (glass only)**, **Own frame**, or a frame copied from an existing system. Frame layers (material, thickness in mm, order) and frame width are editable; the frame's additional heat transfer is read-only.

## My constructions

An opaque construction (generated U-value variant, chosen alternative, or current construction) is saved with **Save to My constructions…** from its row in the Thermal Performance panel, or from the Constructions editor. It then appears as a **My constructions** alternative in every model.

## Save versus Apply

Saving, renaming, removing and editing drafts **never change the model** and add no Undo step. A model changes only when you choose an item and click **Apply** – one change, one Undo. If a library item's material has the same name as, but different properties from, a material already in the model, Apply is blocked ("Its material 'X' differs from the model's material of the same name.") and you must resolve the material definition first.

## Short workflows

- **Glazing variation:** Change… → right-click a system → *New system based on this…* → edit → *Save as predefined* → choose it → Apply.
- **Replace a saved system:** My library → Glazing systems → *Open in Builder…* → edit → *Save and replace*.
- **Save a generated construction:** type a target U → *Save to My constructions…* → name it → reuse it later.

## Current limitations

No Restore, Duplicate or hard delete; no editable declared frame Uf; no frame or opaque material editor; no confirmation when an edited Builder draft is cancelled. See the full guide for details.
