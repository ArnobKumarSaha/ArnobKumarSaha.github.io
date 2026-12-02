# Writing posts

Readers range from beginner to intermediate. Topics span DevOps, engineering, AI, books and personal posts.

- Length: about 180 lines (160–200). If a post needs more, split it into a series.
- Voice: a teacher. "We" do the work together, "you" see the result. Warm and direct, no filler. Personal and book posts may use "I".
- Each post reads top to bottom. Every section builds on the one before it, with no forward references. Define a term where it first appears.
- Use short sentences and plain words, one idea per paragraph.
- Give every concept a concrete example. Technical posts are hands-on: a command, its real output, then what the output means.
- Output blocks must come from a real run. If you couldn't run something, say so and keep `draft: true`.
- Detail for intermediate readers goes in a "Going deeper" section, so beginners can skip it.
- Technical posts end with Cleanup, a Recap of 3–4 bullets, and a teaser for the next episode when part of a series.
- Cite non-obvious facts under References (official docs, man pages). Check that every link opens.
- Series: page bundle `content/posts/<series>-NN-<slug>/index.md` (cover image beside it), front matter `series: ["<Series>"]` and `weight: NN`, title `<Series> #NN: <Title>`, plan in `notes/<series>-plan.md` (not rendered).
