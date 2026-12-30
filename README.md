# Gym Plan – templates

Static files used by the Gym Plan app for Amazfit watches. No user data.

- `templates/gym-plan-template-<lang>.xlsx` – Excel templates (instructions, plan sheet, list of 150 exercises) for importing a plan. Languages: it, en, fr, es, de, pt.
- `plans/index.json` – list of the ready-made plans shown in the app (names and descriptions in 6 languages).
- `plans/<lang>/<id>.json` – the ready-made plans, 15 per language (it, en, fr, es, de, pt).
- `gym-plan-template-<lang>.xlsx` in the root – identical copies kept for older app versions that link to this path. They will be removed later.
