---
title: "Rewriting a book the agents wrote"
title_es: "Reescribir un libro que escribieron los agentes"
dek: Our agents wrote a 35-chapter book on machine learning and checked every claim in it. Now a person is rewriting it, section by section, in an editor we built for that. You edit on the book's own pages, from a laptop or a phone.
dek_es: Nuestros agentes escribieron un libro de 35 capítulos sobre aprendizaje automático y comprobaron cada afirmación. Ahora una persona lo reescribe, sección a sección, en un editor que hicimos para eso. Se edita sobre las páginas del propio libro, desde un portátil o un móvil.
summary: "What we are doing now. The agents wrote and checked LeanGrad, a book on machine learning from first principles, with its training runs moved to a GPU. A person is now rewriting all of it in Books, an editor where saves are drafts, git comes last, and the phone is a first-class place to write."
summary_es: "Lo que estamos haciendo ahora. Los agentes escribieron y comprobaron LeanGrad, un libro sobre aprendizaje automático desde los principios, con sus entrenamientos llevados a una GPU. Ahora una persona lo reescribe entero en Books, un editor donde guardar es un borrador, git llega al final y el móvil es un buen sitio para escribir."
category: architecture
number: 9
date: 2026-12-26
needs_summary: a sandbox for each book's build, and a way to start a book from nothing
needs_summary_es: un entorno aislado para compilar cada libro y una forma de empezar un libro desde cero
needs_label: help out
needs_label_es: ayúdanos
handover: The editor works. But anyone who can sign in can run code on its server, and it can only edit books that already exist. If you have solved either of these for your own tools, tell us.
handover_es: El editor funciona. Pero quien puede entrar puede ejecutar código en su servidor, y solo sabe editar libros que ya existen. Si has resuelto alguno de estos problemas en tus herramientas, cuéntanoslo.
needs:
  - A sandbox for a book's build and figures, so that writing a figure is not the same as having a shell on the server
  - A built-in renderer, so a new book needs only Markdown and not its own site generator
  - Page management in the editor, to add, rename, reorder and delete chapters and parts
  - People who would write a book this way, to tell us what is missing
needs_es:
  - Un entorno aislado para compilar un libro y sus figuras, para que escribir una figura no equivalga a tener una consola en el servidor
  - Un renderizador propio, para que un libro nuevo solo necesite Markdown y no su propio generador de sitios
  - Gestión de páginas en el editor, para añadir, renombrar, reordenar y borrar capítulos y partes
  - Gente que escribiría un libro así, para que nos diga qué falta
---

First, a change of address. This notebook was called (R)Evolution and lived at revolution.mansus.org. It is now called Mansus and lives at [mansus.org](https://mansus.org/). The old address still works.

This issue is about what we are doing right now. Two things are happening, and one feeds the other. The agents have finished writing a book. A person is now rewriting it, in an editor built for that job.

## The book the agents wrote

[LeanGrad](https://github.com/mansus-org/leangrad) is a course in machine learning and GPU computing from first principles. It assumes only that you can program. Its four parts run from "what is a gradient, as a program" to a GPU kernel that beats PyTorch, to distilling a large model into a small one, to a model that teaches itself one skill. The book is [online](https://leangrad.mansus.org): 35 chapters, each built around code you write.

Most of it was written by the agents in [the code factory](/articles/classic-code-factory/), running on our home server. That server has four cores, 15 GB of memory and no GPU. When several agents started training models at once, its load average reached about 194.

So the training moved. A workstation with an AMD Radeon 8060S took the GPU work, with a handoff written as a file. The agent writes its scripts and a `GPU_RUNS.md` at the root of its branch: the commands, the output it expects, and the numbers the chapter needs. The GPU machine pulls the branch and runs the jobs. It commits the small results and the filled-in file to the same branch, then tells the agent. The agent puts the numbers into its chapter and deletes the file before the pull request. Seven runs went through this way for Part IV.

The book's claims were then checked twice. Claims about the code were read in the code and confirmed by running it. Measured numbers were compared with the raw output of their runs.

## Why a person rewrites it

Checked is not the same as written. The facts are right, but the voice is still the agents'. The next job is the voice, and that is a person's job. Felipe is rewriting all 334 sections, one at a time, keeping the facts and the code.

Rewriting a whole book means opening the same files a thousand times. With an ordinary editor you find the paragraph in the Markdown, change it, rebuild the site and look. We wanted to skip all of that, so we built an editor. It is called Books, and it runs at books.mansus.org behind a sign-in.

## Edit the page you are reading

You edit on the book itself. The site is built with every block of text marked with where it came from: the file, and the lines in it. Double-click a paragraph and it turns into its own Markdown, in place. Save, and the editor writes exactly those lines back. The book renders again, and the page reloads at the same spot.

::: figure Fig. 1
![A chapter of the LeanGrad book with one paragraph open as an editing box: the sentence about the Radeon 8060S, with Save and Cancel, and its source file and lines beside them](/articles/images/books-edit.png){colour wide}
A paragraph of chapter 28, opened in place. The box holds lines 10 to 11 of `docs/28-self-distillation.md`, nothing more. A save is refused if the file changed underneath you.
:::

The short strings around the text work the same way: the title, the buttons, the navigation. They live in a small file of their own, so they can be edited on the page too.

## Section by section

For a full rewrite, the rewrite view is better. It splits each chapter at its headings and puts one section beside its original. You can compare against the first version or against the last commit. The left side shows the old text, or the changes word by word. The right side is your version, as Markdown or as a preview.

::: figure Fig. 2
![The rewrite view: a list of chapters with progress bars on the left, and chapter 28's second section in two columns, the original with one word struck through and your version with the new word](/articles/images/books-rewrite.png){colour wide}
Chapter 28, section 2 of 11. "Common" became "usual", and the left side shows it. Each chapter's bar has one segment per section, sized by its words: solid when done, dithered when edited.
:::

"Done, next section" marks the section and opens the next one. Progress lives in a file in the book's repository, so it travels with the text. Paragraphs you changed are wrapped back to the book's width, and the others keep their lines exactly. A rewrite touches only what was rewritten.

## Figures are functions

The book's diagrams are Python functions that write SVG. Double-click a figure and its function opens beside the drawing. Change it and save, and that one figure redraws in about a second. Figures can be moved by dragging, and a new one starts as an empty function. There are no ready-made starting drawings, on purpose: they were not useful.

::: figure Fig. 3
![The figure panel: the Python function that draws a perceptron on the left, and the drawing on the right, with the caption above](/articles/images/books-figure.png){colour wide}
Figure 1.1, the perceptron, as the code that draws it.
:::

## Drafts first, git last

The first version committed every save straight to GitHub. That was slow, since every save waited for GitHub, and a rewrite would have left a commit for every changed word. Now a save is a draft. It goes into a SQLite database and the book's working copy, in about ten milliseconds, and the book renders again from it. Nothing leaves the server.

Commit is a separate act. It takes every draft of a book and pulls in whatever changed on GitHub meanwhile, merging each file three ways. It then pushes one commit under your name. If someone changed the same lines, the editor asks: keep mine, or take theirs. Drafts survive restarts, failed pushes and redeploys. Every minute, each book also pulls in what others pushed, and open pages reload.

::: figure Fig. 4
![The commit panel over the chapter: one file with one line added and one removed, a discard button, a message box and Commit](/articles/images/books-commit.png){colour wide}
One draft, one commit. The panel lists what will go, with a way to drop any of it.
:::

## Any book

The editor started inside LeanGrad. It moved to its own repository on one condition: that it grow into something that can write a book that does not exist yet. So it knows nothing about LeanGrad. A book is any repository with a `book.toml` at its root, saying where things are and how to render them.

```book.toml
title = "The LeanGrad Book"
chapters = "docs/[0-9][0-9]-*.md"
intro = "docs/README.md"
progress = "docs/rewrite.toml"
text = "site/text.toml"
figures = "site/figures"

[build]
command = "cd python && uv run --frozen --group site python ../site/build.py --edit --no-books --out {out}"
draw = "cd python && uv run --frozen python ../site/figures/make.py {names}"
```

The library page lists every book, with its rewrite progress, its drafts and its last commit. A book's build has to do two things: mark each block with its file and lines, and load the editor's script. The editor serves that script and does the rest.

## On the phone

Writing does not only happen at a desk, so the editor works on a phone. It installs as an app: in Safari, Share, then Add to Home Screen. It opens full screen and keeps you signed in. Phones are unreliable about double-clicks on plain text, so the editor counts taps itself. One tap shows a text's buttons above it, and a second tap opens it.

::: gallery Fig. 5
![One tap: the paragraph outlined, its buttons above it](/articles/images/books-phone-tap.png)
![A second tap: the paragraph as Markdown, with Save](/articles/images/books-phone-edit.png)
![Commit, above the bar](/articles/images/books-phone-commit.png)
The same edit on a phone. Offline, the app says so instead of failing; the drafts are on the server, not on the phone.
:::

## What is still open

The editor works, but two things are not solved.

**Trust.** A book's figures are Python, run on the server. So whoever can sign in can run code there. Today that is fine: one person signs in. A second writer needs a sandbox first.

**A new book.** The editor can rewrite any book that already has a site generator. It cannot yet start one from nothing. That needs a template, a renderer of its own, and a way to add and reorder chapters from the editor. That is the next piece of work.
