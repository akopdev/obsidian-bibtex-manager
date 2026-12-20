Literature note template
========================

## Set up the template

1. Inside your vault, create the `Templates` folder and a Markdown note named `Literature note` in it. Paste the template below into the note.
2. Open **Settings → BibTeX Manager**. Under **Templates**, choose `Templates/Literature note.md` for every BibTeX entry type (Article, Book, and so on). The plugin requires all of these settings to be filled before you can create a note. You can reuse this one file for every type or choose different notes for different types. Use paths relative to the root of your vault, including the `.md` extension.
3. To match the example below, create a `Literature` folder in the vault. Set **Custom folder for new notes.** to `Literature` and **Default file name** to `{{citekey}}`. The plugin adds `.md` to the file name.

```markdown
# {{title}}

- Year: {{year}}
- Citation key: `{{citekey}}`

## Notes
```

`{{title}}` and `{{year}}` come from the BibTeX fields. `{{citekey}}` is the key after `@article{` in the example below.

## Try it with a fictional entry

Open the command palette and run **BibTeX Manager: Create**. Paste this entry into the BibTeX text box, leave **Apply template** at **Auto detect** (which selects **Article** for `@article`), and click **Create**.

```bibtex
@article{Rivera2024FieldNotes,
  author = {Avery Rivera},
  title = {Field notes from a small observatory},
  journal = {Example Journal of Observing},
  year = {2024}
}
```

With the settings above, the new note is `Literature/Rivera2024FieldNotes.md`. Its Markdown is:

```markdown
# Field notes from a small observatory

- Year: 2024
- Citation key: `Rivera2024FieldNotes`

## Notes
```
