# CLAUDE.md

Workflow for this study repository. Follow it in every session without being reminded. The format is the same as https://github.com/felipebsa/architecture-studies.

## Adding a note

- When the user says they studied a topic, they will give their own notes, answers and what they solved. Create `notes/<area>/NN-topic-name/` with both `topic-name.en.md` and `topic-name.pt-BR.md`, using only what the user wrote and did.
- Areas are `tailwind`, `react`, `nextjs` and `design`. `NN` is the order of the study session inside the area, starting at `00`. A session can cover several topics: keep them in one note, each as a `##` section separated by `---`. Only create a number when something is actually studied. Empty folders with a `.gitkeep` may hold the name of the next topic. Names are English, lowercase, kebab-case.
- Do not add facts the user did not study. Do not invent sources. If something the user wrote looks wrong, say so before writing it.
- Write the `.en.md` in simple English, like the notes in the reference repository. Then write the `.pt-BR.md` in informal Portuguese ("tá", "pra", "tipo") with the same content. It is not a literal translation.
- Format: `##` headings, short paragraphs, bold for key terms, no emojis, no filler.

## After adding a note

- Add a row to the area table in `README.md` and `README.pt-BR.md`.
- Tick the topic in `ROADMAP.md` and `ROADMAP.pt-BR.md`.
- Put anything the user built into `examples/<area>/NN-name/`, using the same number and area as the note. Exercises stay in English.
- Add any source the user actually used to the References section of both READMEs.

## Git

- Never commit or push on your own. Show the list of changed files and a suggested commit message in English, then wait.

## Study questions

- When the user asks a study question, do not give ready code. Explain with words and point to where the mistake is.
- Only show code if the user asks for it explicitly, or if it is a method or parameter the user has never seen.

## Writing rules

- Plain, direct language. No marketing words, no dramatic one-line closers, no "it's not X, it's Y" sentences, no bold labels at the start of every bullet.
- First person where it makes sense, because these are the user's notes.
- No emojis, no em dashes.
