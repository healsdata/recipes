# Recipe collection

Use the `import-recipe` skill in `.agents/skills/import-recipe/SKILL.md` when
saving a recipe from a URL. For other recipe edits, follow the layout and
conversational tone of `entree/apple-chili.md`.

## Recipe files

- Use one Markdown file per recipe with a lowercase, kebab-case filename.
  Match the folder and primary category below. Preserve additional tags.

  | Folder | Category | README section |
  | --- | --- | --- |
  | `entree/` | `entree` | Entrees |
  | `sides/` | `side` | Sides |
  | `desserts/` | `dessert` | Desserts |
  | `drinks/` | `drinks` | Drinks |
  | `other/` | `other` | Other |

- Use bracketed lists in YAML front matter for `categories`, `yields`,
  `prep`, `cook`, optional `chill`, and `made`. Use `[n/a]` for unknown
  yields or times. Include `chill` only for chilling, setting, or resting.
- Record the actual cooking date in `made` as `[YYYY-MM-DD]`. Use `[n/a]`
  until the user supplies a date. Preserve existing dates on edits.
- Follow `# Recipe Title` with `## Ingredients` (one `* ` bullet per item),
  `## Instructions` (short numbered steps), and `## Notes` (personal notes
  and source attribution when available).
- Preserve personal substitutions, quantities, and units. Some older files
  use different encodings. If fractions look garbled, check the original
  bytes before editing and ask if a quantity remains unclear.

## Index and review

When adding, moving, renaming, or removing a recipe, update `README.md`.
Keep entries alphabetical within each section. Verify each changed link
resolves and its label matches the recipe heading.

Keep recipes the user tried and passed on in `tried-and-pass.md`, grouped
by month or occasion. Only mark a recipe as passed on when the user says so.
