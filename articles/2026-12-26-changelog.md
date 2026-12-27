---
date: 2026-12-26T20:00:00-05:00
title: 2026-12-26 Changelog
summary: The homepage is a sheet of paper now. Words an AI wrote are set in
  that model's own face, and every post carries a label for how much AI went
  into it. Pictures and videos go into the text where they are dropped, and an
  article's earlier versions can be scrubbed through. Tags are a tree, and a
  tag can be a series with drafts on its outline. Bluesky and Mastodon copies
  are written side by side, and a thread comes back as a thread. The AI chat
  is gone.
category: changelog
draft: false
ai-attribution:
  - AIA EAI Claude Opus 5.5 v1.0
ai-about: [AI]
---

## Homepage

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/dae829b1-2afd-4186-b65f-f74e25f9523b.webp" alt="The homepage on a wide window: Hi, I'm Casey! across the top, the newest article, Thinking out loud about Daylight Computer, e-ink, and paper, large in the main column with three more articles in a row under it, and a ruled rail on the right with the h-card, the graph, About Casey, Currently and Exploring."><figcaption>Paper.</figcaption></figure>

* The homepage is "Paper", picked from eight prototypes. The hello runs across the top. The main column has the newest article, three more in a row, then notes in two columns. A ruled rail beside it holds the h-card, the graph, Currently, Exploring and a picture. [#487](https://github.com/caseyg/caseyagollan.com/pull/487)
* An article's main image is placed by its shape: a wide one goes across the card above the title, a tall or square one sits beside it. Sizes are read while the site builds, so nothing jumps as the page loads. [#456](https://github.com/caseyg/caseyagollan.com/pull/456)
* Signed in, the homepage looks the way it does for everyone. Editing is a right-click away, or a finger held still, instead of pencils everywhere. On a phone, article cards keep the whole width for the words. [#447](https://github.com/caseyg/caseyagollan.com/pull/447)
* Currently and Exploring show their bullets. [#466](https://github.com/caseyg/caseyagollan.com/pull/466)

## Who wrote what

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/c2b8efad-013f-450c-90bc-a37f93e30527.webp" alt="Six paragraphs in six faces: a line in my own white type, then Claude's in a pinkish serif, ChatGPT's in black, Gemini's in light blue, GLM's in black, DeepSeek's in lilac, and an unnamed model's in gray monospace."><figcaption>Five models and one nobody named.</figcaption></figure>

* Words an AI wrote can be wrapped in an `<ai>` mark, a few words or whole paragraphs, with `by` naming the model. They are drawn apart from mine, each model in its maker's own face: Claude in Anthropic Serif and ChatGPT in OpenAI Sans, [taken from the labs' own sites](https://caseyagollan.com/2026/12/06/stealing-fonts-from-ai-labs/) and served from mine, Gemini in Google Sans Flex, GLM in Geist and DeepSeek in DM Sans. Any other model is gray iA Writer Duo. After iA Writer's Authorship. [#450](https://github.com/caseyg/caseyagollan.com/pull/450) [#451](https://github.com/caseyg/caseyagollan.com/pull/451)

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/aaf3948a-1eb1-4428-8904-ce3ff52cbae7.webp" alt="Seven labels: No AI in green; Some AI in yellow with Anthropic · Claude Fable 5.2; Some AI alone; Mostly AI in orange with OpenAI · GPT-6.2; AI Slop in red; Some AI with both Claude and Gemini; Mostly AI with Mistral Large."><figcaption>The labels.</figcaption></figure>

* Each post carries a label: No AI, Some AI, Mostly AI or AI Slop, with the maker and model beside it. It shows on the post, on the homepage and in every feed, worked out from the whole article and not just the bit a card shows. The long AI Attribution statement is kept in the post but no longer shown. [#460](https://github.com/caseyg/caseyagollan.com/pull/460) [#464](https://github.com/caseyg/caseyagollan.com/pull/464)
* The composers' options ask the questions behind the label and show the label as it will read. [#491](https://github.com/caseyg/caseyagollan.com/pull/491)
* A Mastodon copy of a post with AI in it goes out under a content warning in the label's words, which can be changed or turned off for each post of the thread. [#459](https://github.com/caseyg/caseyagollan.com/pull/459) [#465](https://github.com/caseyg/caseyagollan.com/pull/465)

## Writing

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/38c3b898-1b04-44ec-8d74-670bea2a6fdf.webp" alt="The note composer with a photo of a person sitting in front of a giant ice cream sundae sculpture placed in the text, the toolbar above reading Saved and Publish."><figcaption>A picture in the text, saved in place.</figcaption></figure>

* A picture dropped on the text, pasted into it or picked with the image button goes into the body where it lands, the way GitHub's comment box takes them. Saving a draft no longer reloads the page. [#452](https://github.com/caseyg/caseyagollan.com/pull/452)
* Videos go in the same way and play in the editor. A phone's .mov is repackaged as MP4 in the browser before it uploads, without re-encoding, so it starts playing at once and stays small. [#501](https://github.com/caseyg/caseyagollan.com/pull/501) [#502](https://github.com/caseyg/caseyagollan.com/pull/502) [#505](https://github.com/caseyg/caseyagollan.com/pull/505)

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/4be6e632-e217-4d0d-9c11-8eddaa9cc4cc.webp" alt="The rich editor with two screenshots side by side under a paragraph, each with an ALT mark in its corner, and a caption under them."><figcaption>Pictures given room, with an ALT mark.</figcaption></figure>

* Pictures in the editor have the space around them they have on the post. Alt text is an ALT mark on the picture, filled when there is some, that opens a small field. Enter on a picture starts a new line under it. [#503](https://github.com/caseyg/caseyagollan.com/pull/503) [#504](https://github.com/caseyg/caseyagollan.com/pull/504)
* A link typed in Markdown in a caption is a link. Pasting an address over selected words links them. [#453](https://github.com/caseyg/caseyagollan.com/pull/453) [#454](https://github.com/caseyg/caseyagollan.com/pull/454)
* Properties start folded, the formatting bar stays put while the page scrolls, and post options float above the bottom toolbar. In Properties, a thread's posts and photos are tiny previews that scroll sideways. [#462](https://github.com/caseyg/caseyagollan.com/pull/462) [#484](https://github.com/caseyg/caseyagollan.com/pull/484) [#486](https://github.com/caseyg/caseyagollan.com/pull/486)

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/b6b032d6-c593-4176-ab2a-4aef77ce2bf3.webp" alt="The article composer with post options open: Slug reads notes-on-readable-addresses, made from the title Notes on Readable Addresses."><figcaption>A slug from the title.</figcaption></figure>

* New posts get a readable address made from the title, or the first five words, in place of a random id. It shows as I type and can be changed. [#489](https://github.com/caseyg/caseyagollan.com/pull/489)
* Tags in the composer are chips that suggest the tags I already use. [#485](https://github.com/caseyg/caseyagollan.com/pull/485)
* The count in the corner is words, reading time or nothing, by click. [#482](https://github.com/caseyg/caseyagollan.com/pull/482)
* Publishing a draft opened from the drafts hub works again. It had been silently doing nothing. [#506](https://github.com/caseyg/caseyagollan.com/pull/506)

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/f6d1cd28-d7d1-4ae1-8053-2fb85746eae8.webp" alt="Stealing fonts from AI labs, with a bar along the bottom of the window: a clock, a slider part way along, and 7 Dec 2026, 04:55, version 5 of 9."><figcaption>Version 5 of 9.</figcaption></figure>

* Articles have a clock in their meta line. It opens a slider along the bottom that swaps in each earlier version of the title, summary and words. Only versions from while the post was public are shown. The composers have the same clock, with Restore. [#507](https://github.com/caseyg/caseyagollan.com/pull/507)

## Drafts

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/c1bebf37-0874-450d-8723-bc1311194611.webp" alt="The drafts hill chart drawn as a scribble: a wobbly line from Had an idea, a tangle of loops labelled No fucking idea what I was even trying to say, and a clean run to Send tweet, with drafts as dots along it."><figcaption>The messy middle.</figcaption></figure>

* The drafts hill is a messy middle now: a wobble out of the idea, a tangle that doubles back on itself, and a clean run to the end. [#472](https://github.com/caseyg/caseyagollan.com/pull/472)
* Drafts live on my Otso drafts hub, the same one the Otso apps use, so a draft started on my phone opens in /new and saves merge instead of overwriting. If the hub is down, /new lists the copies it keeps in GitHub. [#493](https://github.com/caseyg/caseyagollan.com/pull/493) [#494](https://github.com/caseyg/caseyagollan.com/pull/494)
* [/posts/edit/](https://caseyagollan.com/posts/edit/) lists every draft in one searchable list, in my own order from the hub, dragged into place and synced live, with tag filters. Drafts written by other apps are dated by their last change. [#473](https://github.com/caseyg/caseyagollan.com/pull/473) [#481](https://github.com/caseyg/caseyagollan.com/pull/481) [#498](https://github.com/caseyg/caseyagollan.com/pull/498)
* [/posts/list/](https://caseyagollan.com/posts/list/) is one line per post, and opens each post's editor when I'm signed in. [/posts](https://caseyagollan.com/posts/) stays the feed. [#473](https://github.com/caseyg/caseyagollan.com/pull/473) [#479](https://github.com/caseyg/caseyagollan.com/pull/479) [#483](https://github.com/caseyg/caseyagollan.com/pull/483)

## Tags and series

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/8f05d3fb-a613-4562-ae92-143b2fc8797d.webp" alt="The tags page as a tree: technology with calm-technology, distributed-web, indieweb and atmosphere under it, each with a short description; organizing with governance, cooperatives and readinggroup nested inside; then g9x, meta and its children, reading and research."><figcaption>Tags as a tree.</figcaption></figure>

* Tags are a tree with descriptions. [/tags/](https://caseyagollan.com/tags/) shows it, and a parent's page includes its children's posts. Tag pages have proper headers with the description and the tags under them. [#495](https://github.com/caseyg/caseyagollan.com/pull/495) [#499](https://github.com/caseyg/caseyagollan.com/pull/499)
* I arrange them at /tags/edit by dragging or from the keyboard. Renaming keeps the old address working and rewrites the posts, Option-click merges tags, and hidden tags drop out of the menus. It saves after a quiet spell and never drops a change. [#495](https://github.com/caseyg/caseyagollan.com/pull/495) [#496](https://github.com/caseyg/caseyagollan.com/pull/496) [#497](https://github.com/caseyg/caseyagollan.com/pull/497)

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/3ee3ed83-f044-4d9f-9f69-0154aa44c994.webp" alt="The changelog tag page opening with a numbered outline: 2026-11-14 Changelog with two later changelogs nested under it, What changed in December in a quieter ink as a draft title, then #indieweb, and an Arrange button."><figcaption>A series, with a draft in it.</figcaption></figure>

* A tag can be a series. Its page opens with an outline in my order: posts, other tags, and drafts by their working titles in a quieter ink, filling in as they're published. A draft's title shows only once I say so in its hill panel. [#509](https://github.com/caseyg/caseyagollan.com/pull/509) [#511](https://github.com/caseyg/caseyagollan.com/pull/511) [#512](https://github.com/caseyg/caseyagollan.com/pull/512)
* A post in a series ends with "2 of 4" and links to the posts before and after. A new draft can be started from the outline, and a series' page shows the hill for its own drafts. [#510](https://github.com/caseyg/caseyagollan.com/pull/510)

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/892d622c-6e80-44f4-9f73-75ddacda97b4.webp" alt="The end of a changelog: #changelog 2 of 4, with 2026-11-14 Changelog on the left and 2026-11-28 Changelog on the right."><figcaption>Previous and next.</figcaption></figure>

## Bluesky and Mastodon

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/e56a07c1-a13f-4e6d-9022-5899896cc879.webp" alt="Two columns side by side, Bluesky and Mastodon, each a numbered thread with pictures on its posts and a count against 300 or 500. The Bluesky post mentions @aaronpk.com, the Mastodon one @aaronpk@aaronparecki.com."><figcaption>One thread for each network.</figcaption></figure>

* The syndicate page writes Bluesky and Mastodon side by side, each with its own thread and limit. Any picture from the post can go on any post of either thread, and pictures of my own can be dropped or pasted onto them. [#455](https://github.com/caseyg/caseyagollan.com/pull/455) [#467](https://github.com/caseyg/caseyagollan.com/pull/467)
* Linked, the two threads are written once and mentions become each network's handle, from the people I've grouped, with a table to change them by hand. [#468](https://github.com/caseyg/caseyagollan.com/pull/468)
* The composer has the same copies and threads behind Customize, so a post can go out as a thread from /new. [#413](https://github.com/caseyg/caseyagollan.com/pull/413) [#455](https://github.com/caseyg/caseyagollan.com/pull/455)

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/5e7d2544-186c-465d-9283-a9a64ba73a48.webp" alt="The syndicate page on a phone for a note already sent: its Bluesky and Mastodon links, and a new post being added under the sent one, with Post."><figcaption>Adding to a sent thread.</figcaption></figure>

* A thread that has gone out can be added to later. The new posts go as replies to the end of each network's thread. [#457](https://github.com/caseyg/caseyagollan.com/pull/457)
* Save thread on the syndicate page used to send the post. It saves. [#461](https://github.com/caseyg/caseyagollan.com/pull/461)

## Responses

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/f63dfa21-005a-4561-9a9d-14d91fe4cdaf.webp" alt="The Webmentions section on a phone: 13 favorites as a row of faces, some with 2× and 4× counts, 3 reposts, then my thread as a numbered run, 1/13 and 4/13 with likes under each and 2 more posts folded between."><figcaption>My thread, folded.</figcaption></figure>

* A post sent as a thread shows the thread under it: my posts in order joined by a line, each with the replies to it, folded to the ones anyone answered. It starts at the first post, and the two networks' copies show once. [#469](https://github.com/caseyg/caseyagollan.com/pull/469) [#470](https://github.com/caseyg/caseyagollan.com/pull/470)
* Likes and reposts are read from every post of the thread. Someone who liked four of them shows once with a 4×, and every like still counts in the total. [#458](https://github.com/caseyg/caseyagollan.com/pull/458) [#474](https://github.com/caseyg/caseyagollan.com/pull/474) [#477](https://github.com/caseyg/caseyagollan.com/pull/477)
* Mastodon responses are read directly again. They had been arriving only through Bridgy since I put an elephant in front of the profile link's name. [#471](https://github.com/caseyg/caseyagollan.com/pull/471)
* A link to #webmentions jumps there once the responses have loaded. [#475](https://github.com/caseyg/caseyagollan.com/pull/475)

## Stats

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/ff9309c0-f15d-492d-9d10-8d7663187a7b.webp" alt="Two charts on the stats page, posts a month and words a month from 2017 to 2026, each bar stacked by type in shades and hatchings of white, with likes and reposts in dark ink on top."><figcaption>Stacked by type.</figcaption></figure>

* The charts on [/posts/stats/](https://caseyagollan.com/posts/stats/) stack by post type, in shades and hatchings of one white, with likes and reposts in a dark ink on top. [#478](https://github.com/caseyg/caseyagollan.com/pull/478)
* A tooltip lists posts under the figure they belong to and stays on the screen. [#445](https://github.com/caseyg/caseyagollan.com/pull/445) [#448](https://github.com/caseyg/caseyagollan.com/pull/448)
* The owner-only people page fits a phone, suggests people's own sites from their profiles, and counts posts that link a person's site for them. [#443](https://github.com/caseyg/caseyagollan.com/pull/443) [#446](https://github.com/caseyg/caseyagollan.com/pull/446) [#449](https://github.com/caseyg/caseyagollan.com/pull/449)

## Posts

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/4efbdb48-d24a-4bbc-8475-62c703eaaccc.webp" alt="An RSVP post: a card with a check mark, Going, Radical Approaches to Radical Materials: Zine Cataloging in Action, and ala-events.zoom.us."><figcaption>An RSVP.</figcaption></figure>

* Every structured post type is drawn as a fact card: events, RSVPs, checkins, reviews, recipes, reads, workouts and the rest. Untitled ones get a real name in the tab. [#490](https://github.com/caseyg/caseyagollan.com/pull/490)
* Filtering posts to photos shows the photo grid, with its pictures sized ahead of time. [#476](https://github.com/caseyg/caseyagollan.com/pull/476) [#480](https://github.com/caseyg/caseyagollan.com/pull/480)
* [SocialSpec](https://socialspec.org): the feeds I follow at /.well-known/following.opml, my about page as Markdown, and my h-card as a vCard. [#508](https://github.com/caseyg/caseyagollan.com/pull/508)
* Articles and bookmarks are written to my AT Protocol repository, articles as [Standard.site](https://standard.site) documents. Events and RSVPs will be too. [#492](https://github.com/caseyg/caseyagollan.com/pull/492) [#521](https://github.com/caseyg/caseyagollan.com/pull/521)

## Removed

* The AI chat is gone: the /chat pages, the chat beside every page, its skills and connections, and voice dictation. The connector that lets Claude read the site stays. [#500](https://github.com/caseyg/caseyagollan.com/pull/500)

## Plumbing

* A build no longer fails when the wiki's sitemap comes back empty, which had kept a new post off every list for an afternoon. [#488](https://github.com/caseyg/caseyagollan.com/pull/488)
* A pull request that moves the content pointer fails its checks. One did, and briefly put the site's posts back a version. [#463](https://github.com/caseyg/caseyagollan.com/pull/463)
