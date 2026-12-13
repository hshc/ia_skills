---
name: charte-graphique-adapter
description: Integrate a graphic charter from a user-provided document template and create or update a reusable document-type skill. Invoke with help for properties, list for generated skills, or no argument to start integration.
---

# Adaptateur de chartes graphiques

This skill manages **workflow 1: integrating a charter**. It creates or updates a separate **workflow 2 skill** (`charte-graphique-<type>`) that applies integrated charters to documents. Do not confuse integrating a charter with applying one.

## Help

When the user invokes `/charte-graphique-adapter help`, first provide a concise summary like the earlier command-oriented help, covering all of the following:

- **Name and purpose:** `charte-graphique-adapter` integrates and versions charters; it does not apply them directly.
- **Commands:** `help` shows these properties; `list` lists the generated document-type skills; with no argument, start the interactive charter-integration workflow.
- **Supported document types:** `ppt`, `word`, `drawio`, `plantuml`, `autre`, and saved custom types.
- **Integration steps:** choose a type, name the charter, provide a template path, resolve any access issue, inspect the source, then create or update the type skill.
- **Generated skill commands:** `/charte-graphique-<type> <charter-name>` applies a named charter; `list` lists charters; no charter name applies the most recently integrated charter. `versions <charter-name>` lists that charter's versions; `use <charter-name> <version-id>` activates a previous version. `release` creates a clean copy of a working document.
- **Document interactions:** generated skills define hidden iteration state and visible interaction objects appropriate to their document format. Their `help` explains both and the release process in detail.
- **Storage and versioning:** personal skills live under `~/.agents/skills/`; each type skill stores its charter data and version history in its own folder. Existing data is archived before replacement.
- **Portability:** generated skills must support Windows, Linux, and macOS; report platform-specific requirements and any platforms not tested.
- **Access and source fidelity:** only use templates the user has made accessible; do not invent brand rules or claim to have inspected inaccessible sources.

After the summary, offer the user the option to view the complete `SKILL.md` of `charte-graphique-adapter`, using the available user-question interface. Do not display it automatically. If the user accepts, read the current file from this skill's base directory and show its complete contents, including frontmatter, without summarizing or truncating; alternatively open the actual file in an available editor if the user can view the whole file there. If the file cannot be read or opened, explain the limitation. If the user declines or cancels, leave it undisplayed.

## List generated skills

When invoked as `/charte-graphique-adapter list`, inspect immediate `charte-graphique-*` folders in `~/.agents/skills/`, excluding `charte-graphique-adapter`. List each generated skill as `/charte-graphique-<type-slug>` with its type. Identify generated skills by `createdBy: "charte-graphique-adapter"` in their `chartes/index.json`. For older skills without that marker, report folders containing both `SKILL.md` and `chartes/index.json` separately as possible legacy generated skills, without claiming verified provenance. Do not treat other similarly named folders as generated skills.

If none are found, say so. If a folder or registry cannot be read or contains invalid data, report the limitation rather than presenting the list as complete. This command is read-only and must not start integration.

## Workflow 1: integrate a charter

Run this workflow when invoked without an argument, or when the user explicitly asks to integrate a charter. Do not run it for `help` or `list`.

1. Ask the user to choose one of `ppt`, `word`, `drawio`, `plantuml`, `autre`, or a previously registered custom type. If there are registered custom types, include them in the choices.
2. If the user chooses `autre`/other, ask for the type's display name. Derive a lowercase, hyphenated slug; remove unsafe path characters and reject an empty slug. Save the display name and slug in `~/.agents/skills/charte-graphique-adapter/types.json` so the type is offered next time. Create the registry if needed. Do not overwrite another type on a slug collision; ask the user to disambiguate.
3. Ask for the charter name. Preserve the display name; derive a safe slug for filenames. Reserve the command names `help`, `list`, `versions`, `use`, and `release` and ask for another name if a charter name conflicts with one. If that charter already exists for the selected type, clearly say it will be updated and versioned before proceeding.
4. Ask for the template path. Accept a file or directory as appropriate to the type. Inspect only paths the user has provided or explicitly selected. If access fails, explain what is inaccessible and ask the user to provide an accessible path or grant access through the supported interface; never work around access controls.
5. Inspect the accessible template and extract only evidence-backed, reusable rules relevant to that type: layout, colors, typography, spacing, components, voice, or diagram conventions as applicable. Preserve source-specific details and flag uncertainty. Do not invent missing specifications or silently resolve conflicting sources.
6. Create the skill folder `~/.agents/skills/charte-graphique-<type-slug>/` if it does not exist. Create its `SKILL.md` as the type-specific application skill described below. Keep its description and instructions generic to the type; store charter-specific guidance separately so multiple named charters can coexist.
7. Store charter state in `~/.agents/skills/charte-graphique-<type-slug>/chartes/`. Keep an `index.json` there with `createdBy: "charte-graphique-adapter"`, each charter's display name, slug, active version, latest version, and a `defaultCharterSlug` pointing to the most recently integrated charter. Store each immutable charter version as `chartes/<charter-slug>/versions/<version-id>/charte.md` and `metadata.json`. Metadata records the source path, integration time, and version identifier. Treat source paths as references, not proof that the file will remain accessible later.
8. Before every change to an existing type skill, preserve its current `SKILL.md` under `versions/skill/<version-id>/SKILL.md`. When updating an existing charter, never replace or delete its previous version; write a new immutable version folder instead. Then update the charter's active/latest version and set `defaultCharterSlug` to the charter most recently integrated. Use sortable UTC timestamps for version IDs, adding a suffix if needed to avoid collisions. Never silently overwrite existing files.
9. Verify the resulting files, document-interaction and release requirements, and portability requirements below. Report the generated skill name, charter name, version, default-charter status, source/access limitations, and platforms actually tested. Do not claim completion if writes or verification failed; do not claim a platform was tested when it was not.

## Workflow 2: generated type skill contract

Every generated `/charte-graphique-<type-slug>` skill must:

- Interpret `help` as a request to explain that type skill's purpose, available charters, default charter, and commands, as well as the detailed internal workflow described below.
- Apply the explicitly named charter when invoked as `/charte-graphique-<type-slug> <charter-name>`.
- Interpret `list` as a request to show all registered charter display names for that type and identify the default.
- When no charter name is supplied, read `defaultCharterSlug` from `chartes/index.json` and use that charter's active version. Initially this is the most recently integrated charter; `use` may activate an earlier version of it.
- Interpret `versions <charter-name>` as a request to list that charter's saved version identifiers and dates.
- Interpret `use <charter-name> <version-id>` as a request to activate that saved version for future use of that named charter. Preserve all other versions. Report an unknown charter or version clearly and do not silently fall back.
- Interpret `release` as a request to create a clean copy of a working document using the release workflow below, not as a charter name. If the source document is not clear, ask the user to identify it.
- Apply the charter as a companion to a document-specific processing skill when requested. Do not replace the responsibilities of that processing skill.
- Support Windows, Linux, and macOS: use platform-neutral instructions and paths relative to the skill directory or resolved home directory. If scripts are necessary, use a runtime available on all three platforms or provide equivalent platform-specific implementations; do not assume a particular shell, path separator, drive letter, font, or OS-specific executable.
- Bundle reusable non-sensitive charter resources when permitted, reference them by relative path, and avoid depending on the original machine's absolute template path. Identify any assets, fonts, tools, licenses, or permissions that must be supplied separately; explain how to configure them on each platform and report missing requirements rather than silently substituting.
- Verify applicable behavior on each available platform, including loading the skill, locating charter data, listing, selecting, and switching versions. Record which platforms were actually tested and explicitly identify untested platforms and unresolved limitations; never claim cross-platform verification based only on the current operating system.
- Follow only rules recorded in the selected charter version. If its source is missing, conflicting, or insufficient, disclose the limitation and ask for guidance where needed.
- Check the result against the selected charter and disclose material deviations. Do not claim compliance with rules that were not inspected.

### Document interaction, iteration, and release

For each document type, the generated skill's Markdown must specify a concrete, format-appropriate mechanism for both hidden AI iteration state and one or more visible user-interaction objects. Choose native, editable objects appropriate to the format and compatible with the user's document tools; do not assume hidden objects are confidential. If the format or available tools cannot support a reliable mechanism or cleanup, explain the limitation and ask the user how to proceed rather than claiming support.

- Use hidden state to retain minimal, useful information between iterations, such as a compact work summary, the applied charter/version, and enough source or revision information to recognize stale state. Reuse it only after checking it against the current document; reconcile or refresh stale state rather than treating it as authoritative. Avoid storing secrets or unnecessary document content. Efficient reuse may reduce repeated work but does not guarantee credit savings.
- Make visible interaction objects easy to locate and edit in the document. Explain how user feedback in them is read, applied, and updated without confusing it with document content.
- Give every AI-created interaction object or field an unambiguous, type-specific marker or namespace, recorded in the generated skill. Record its location and how it can be identified, read, updated, and removed. Never treat ordinary document content, unrelated comments, notes, metadata, or unmarked objects as disposable.
- `release` must create a separate output copy, preserve the original working document, and remove all marked hidden and visible interaction artifacts created by the mechanism, including their associated references or metadata. Preserve the actual document content, charter styling, and unrelated user data. Do not overwrite an existing output without explicit user approval.
- Verify the output can be opened or parsed by the available format tools, that no known marked interaction artifacts remain, and that intended content and styling are preserved. If identification, removal, or verification is incomplete, report the limitation and do not claim the release is clean. Do not delete ambiguous or unmarked user data.
- The generated skill's `help` must explain in detail how the mechanism works internally: chosen object types, markers, locations, lifecycle, how state is checked and reused, how users interact with visible objects, any privacy and credit-saving limitations, and the release command's cleanup and verification. Include platform-specific dependencies and limitations.
- When creating or updating a generated skill, validate its instructions against the chosen document format and, where available, exercise an iteration and a release on a representative copy. Verify that marked artifacts disappear while content, styling, unrelated data, and the original remain intact. Clearly report any validation not performed.

Use the exact command forms above in the generated skill's help text. Do not create a type skill until an integration has produced charter data for that type.