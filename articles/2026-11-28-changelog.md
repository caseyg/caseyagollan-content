---
date: 2026-11-28T19:30:00-05:00
title: 2026-11-28 Changelog
summary: A day on tables. Talking to a table writes notes, and a ramble comes
  out as a mind map. Mind map mode builds a tree from the keyboard, and pasted
  Markdown lands as one. A sidebar of everything I saved this week sits beside
  the canvas. Drafts sit on a hill chart on the posts page. Still in progress
  are voice notes kept as chats, changing a post's type, and reading the words
  in 54,000 saved pictures.
category: changelog
draft: false
ai-attribution:
  - AIA EAI Claude Fable 5.2 v1.0
updated: 2026-12-07T00:15:26-05:00
---

## Voice

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/11/0c344a0d-7e25-4d98-8864-76f676030de7.webp" alt="A table after a voice note: two topics, Things I'm working on and Things I want to do, each with short notes branching from it by arrows, and a label above the microphone reading Added 8 notes."><figcaption>A ramble, set down as two topics and their branches.</figcaption></figure>

* A microphone in the table toolbar writes what it hears into text blocks as the words arrive, and starts a new block at each pause. Deepgram Flux on Workers AI listens, with the browser's own dictation as the fallback. [#294](https://github.com/caseyg/caseyagollan.com/pull/294)
* Spoken commands change the table and are left out of what is written down: connect, draw a shape, move, arrange, reword, recolour, remove. "Select the pricing note", "undo twice" and "redo" are matched as the words arrive, without a model. [#296](https://github.com/caseyg/caseyagollan.com/pull/296) [#297](https://github.com/caseyg/caseyagollan.com/pull/297) [#322](https://github.com/caseyg/caseyagollan.com/pull/322)
* A ramble becomes a mind map. A passage that lists several things comes back as short labels, each hung from its topic, with filler dropped. "Actually make that", "scratch that" and "that's all" change the last note, remove it, or end the voice note. [#297](https://github.com/caseyg/caseyagollan.com/pull/297) [#322](https://github.com/caseyg/caseyagollan.com/pull/322)
* A note said about a sticky is a sticky, and one said about text is text. "Turn all of the sticky notes into text boxes" changes shapes where they stand, arrows kept. A spoken heading is a Markdown heading. [#300](https://github.com/caseyg/caseyagollan.com/pull/300) [#315](https://github.com/caseyg/caseyagollan.com/pull/315) [#322](https://github.com/caseyg/caseyagollan.com/pull/322)
* "Show similar items" opens the Add drawer on what is like the selection, and "add the first three" adds from its numbered list. [#310](https://github.com/caseyg/caseyagollan.com/pull/310)
* The voice menu keeps a list of known words, learnt from my corrections and synced between devices, and a counter of speech minutes, model tokens and about what they cost. [#297](https://github.com/caseyg/caseyagollan.com/pull/297)
* The chat's composer has the same microphone. A pause corrects what was heard and sends it, and listening carries on. [#299](https://github.com/caseyg/caseyagollan.com/pull/299)

## Mind maps & layouts

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/11/e201eff1-a8a7-4f9f-9250-cacc7046a1f9.webp" alt="A table in mind map mode: Garden in large type with arrows to Beds, Paths and Shed, further branches from Beds and Paths, and a panel at the top left listing the keys that move around, build and change the tree."><figcaption>Mind map mode, with its keys listed by pressing <code>?</code>.</figcaption></figure>

* Mind map mode hands the keyboard to the tree. Arrows walk it, Tab adds a child, ⌘Enter a sibling, Shift+Tab a parent, Option+arrows move a node, and each change sets the tree out again. The keys follow Knotend's. [#311](https://github.com/caseyg/caseyagollan.com/pull/311) [#326](https://github.com/caseyg/caseyagollan.com/pull/326)

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/11/a1186c22-9a5e-474f-80f4-a613dc00a398.webp" alt="A workshop plan pasted as Markdown and drawn as a tree growing to the right: Workshop plan, then Before, During and After, each with list items branching off, with bold, italics, a link, code and struck-through words kept."><figcaption>A pasted Markdown outline, in the Outline layout.</figcaption></figure>

* Markdown pasted on a table, or a `.md` file dropped on it, becomes a tree: a text block per heading and list item, with an arrow from the one it sits under. Bold, italics, code and links are kept, and one undo removes the whole tree. [#301](https://github.com/caseyg/caseyagollan.com/pull/301)
* Outline is a new layout that grows to the right, the way MindNode draws a mind map to one side. [#302](https://github.com/caseyg/caseyagollan.com/pull/302)
* A Layout menu in the toolbar sets out the whole table or the selection. It stays open so layouts can be tried one after another, and leaves the view where it is. Auto layout keeps one chosen layout as things are added. [#293](https://github.com/caseyg/caseyagollan.com/pull/293) [#307](https://github.com/caseyg/caseyagollan.com/pull/307) [#313](https://github.com/caseyg/caseyagollan.com/pull/313)
* A More menu holds the rest of tldraw's tools: areas, media, shapes, line, highlighter and laser. Right-clicking the canvas opens a menu with everything the toolbar does. [#293](https://github.com/caseyg/caseyagollan.com/pull/293) [#303](https://github.com/caseyg/caseyagollan.com/pull/303)

## Tables

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/11/6dd5f29d-081b-464d-a391-63aea4d493b2.webp" alt="A table of cards with a sidebar on the right titled Add to table: Recent and Search tabs, Past week, 2 weeks and Month, pills for Posts, Are.na, Raindrop and Readwise, and a list grouped under Today and Yesterday where things already on the table are gray."><figcaption>The week's posts and saves beside the table.</figcaption></figure>

* The Add menu has a Recent feed: the site's posts and my Are.na, Raindrop and Readwise saves as one list, grouped by day. It can stay open as a sidebar, where things already on the table are gray, shift-click selects a range, and a drag takes the selection together. [#292](https://github.com/caseyg/caseyagollan.com/pull/292)
* Similar lists what is saved that is like the selection: blocks, stickies, text and areas by their words, a picture by how it looks. Things added from it get an arrow from what was selected. [#292](https://github.com/caseyg/caseyagollan.com/pull/292) [#304](https://github.com/caseyg/caseyagollan.com/pull/304) [#312](https://github.com/caseyg/caseyagollan.com/pull/312)
* Dropping something onto a sticky note joins the two with an arrow. A sticky made from another's edge is joined to it too, and removing something removes arrows left with an end on nothing. [#311](https://github.com/caseyg/caseyagollan.com/pull/311) [#317](https://github.com/caseyg/caseyagollan.com/pull/317)
* Text blocks are only as wide as their words, with a handle on the right edge that sets where lines wrap. Dropping one on another combines them, and Enter divides one. [#294](https://github.com/caseyg/caseyagollan.com/pull/294) [#318](https://github.com/caseyg/caseyagollan.com/pull/318)
* A table still called "Untitled table" names itself from what is on it once it's left. Names I typed are never changed. [#306](https://github.com/caseyg/caseyagollan.com/pull/306)
* New table is a gray first card in the grid, not a blue button under the nav. [#298](https://github.com/caseyg/caseyagollan.com/pull/298)
* A Post button starts a draft post from a table, embedded live or as a picture of the whole canvas. [#295](https://github.com/caseyg/caseyagollan.com/pull/295)
* From the Claude connector, table tools change a table with no canvas open. Arrows that share a side of a card fan out, and labels slide clear of cards and each other. [#291](https://github.com/caseyg/caseyagollan.com/pull/291)

## Words in pictures

* A vision model on Workers AI reads the words in each saved picture and writes a description of what it shows. Both are kept in the private copy of my saves, searched with the documents that show the picture, and used for Similar. [#304](https://github.com/caseyg/caseyagollan.com/pull/304) [#316](https://github.com/caseyg/caseyagollan.com/pull/316) [#319](https://github.com/caseyg/caseyagollan.com/pull/319)
* Resized copies of a picture share one reading, words too small to read for certain are left out, and an answer stuck repeating itself is cut. [#319](https://github.com/caseyg/caseyagollan.com/pull/319) [#321](https://github.com/caseyg/caseyagollan.com/pull/321) [#323](https://github.com/caseyg/caseyagollan.com/pull/323)
* A reading round takes as many pictures at once as the model will, starting at ten and growing to 48, and halves when the model says it's busy. [#325](https://github.com/caseyg/caseyagollan.com/pull/325)
* All of November's Cloudflare Images transformations turned out to come from embedding those pictures, none from visitors. Resizing by URL, which nothing on the site used, is turned off.

## Publishing

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/11/d819bebf-6a22-4831-8fae-7c1c20a09836.webp" alt="A hill-shaped curve under a Drafts heading, labelled Figuring it out on the left slope and Getting it done on the right, with four dots along it, one of them titled 2026-11-28 Changelog on the way down."><figcaption>Drafts on the hill.</figcaption></figure>

* `/posts` opens with my drafts as dots on a hill chart, after Basecamp's: figuring it out on the way up, getting it done on the way down. I drag a dot to place it and press it to open the draft. Visitors see the dots and a title on hover, and only for drafts I've chosen to show. [#320](https://github.com/caseyg/caseyagollan.com/pull/320)

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/11/5197d206-c2d6-499f-b173-2100ee42da7e.webp" alt="The composer's bar on a phone: close, the post type menu, a hill icon, a drafts count and a three-dot menu as round icon buttons, then Save draft and Publish, above a note that reads A thought about tables and areas."><figcaption>The composer's bar on a phone.</figcaption></figure>

* The composer and the post editor share one bar, with a ⋯ menu that holds Open on GitHub, Syndicate and Delete draft. Deleting always asks first. [#324](https://github.com/caseyg/caseyagollan.com/pull/324)
* The chat's search index is cached per source, which fixes two chat tests that failed only in the full run. [#309](https://github.com/caseyg/caseyagollan.com/pull/309)

## In progress

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/11/7d4d42ee-1e72-4eaf-be05-c7cb80f71e5d.webp" alt="The chat list beside a table: a group headed This table holding two chats, one marked with a microphone, above the rest of the chats by date."><figcaption>A table's own chats, with a voice note among them.</figcaption></figure>

* Voice notes kept as chats: each one becomes a thread of what was said and what was made of it. Opening the chat from a table lists that table's chats first, and a chat's page shows the pages and tables it has been to. [#327](https://github.com/caseyg/caseyagollan.com/pull/327)
* Changing a post's type from the type menu, carrying its fields over to the new type and asking first when something would be lost.
* Reading the words in all 54,000 or so saved pictures, running in the background.
