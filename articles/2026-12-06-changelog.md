---
date: 2026-12-06T00:30:00-05:00
title: 2026-12-06 Changelog
summary: The homepage is a front page now, with recent writing and notes above
  the graph, and I can change its text, its links and the graph itself in
  place. A stats page counts my posts. The editor reads pasted Markdown, saves
  as I type, sets a picture's layout and can delete a post. Publishing sends
  social copies and Webmentions by itself again. Tables grew areas, history
  and calls, then moved out to sandtable.place, and live cursors are gone.
category: changelog
draft: false
ai-attribution:
  - AIA EAI Claude Fable 5.2 v1.0
---

## Homepage

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/0984fb54-2f77-4ae4-b1ca-a1aa4ad52ebb.webp" alt="The homepage: a waving hand and Hi, I'm Casey! in large type, then the newest article, Cooperatives can do things that don't scale, with a drawing of a shopping cart and its opening lines, beside a column of three recent changelogs under a Writing link."><figcaption>The front page, with the newest article large.</figcaption></figure>

* The homepage is a front page. Under the hello, the newest article runs large with three more beside it, then three recent notes in a row, then the graph, Currently and Exploring, and the h-card. [#424](https://github.com/caseyg/caseyagollan.com/pull/424)
* The hello is telescopic text I can edit on an owner page, written as a nested Markdown list where each indent is what a phrase unfolds to. Saving commits it to GitHub. [#420](https://github.com/caseyg/caseyagollan.com/pull/420) [#421](https://github.com/caseyg/caseyagollan.com/pull/421)

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/22634b92-7158-4a97-b435-218dbb828b41.webp" alt="The homepage text editor on a phone: Write and Preview tabs over a nested Markdown list that starts Hi, I'm, Casey!, and indents into Casey A. Gollan, I lead a team building AI productivity platforms, and so on."><figcaption>The hello, as a nested list.</figcaption></figure>

* Currently, Exploring, the bio and the profile links are edited where they sit, behind a pencil. The links can be reordered and removed, and are drawn as outline buttons. [#423](https://github.com/caseyg/caseyagollan.com/pull/423) [#436](https://github.com/caseyg/caseyagollan.com/pull/436)

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/32440187-7712-4771-acd4-f0d68ebc4608.webp" alt="The homepage's h-card being edited on a phone: a Bio box, then a name and an address field for each of Mastodon, Bluesky, GitHub and Wiki with arrows to reorder and a bin to remove, Add link, Save and Cancel."><figcaption>Bio and links, edited in place.</figcaption></figure>

* The graph is edited in the graph. Right-clicking a topic, or holding a finger on it, offers Add text, Add link, Connect, Move to, Rename and Remove, and a small bar in the corner folds or unfolds everything, undoes, and saves to GitHub as a Markdown file. It began earlier the same night as a page of its own. [#426](https://github.com/caseyg/caseyagollan.com/pull/426) [#437](https://github.com/caseyg/caseyagollan.com/pull/437)

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/edda184a-e6fe-446b-a99c-959ba74931bb.webp" alt="The homepage graph on a phone with a menu open on the topic Education: Add text, Add link, Connect, Move to, Rename and Remove, and a two-button bar in the corner for unfolding and folding."><figcaption>Holding a finger on a topic.</figcaption></figure>

* A link can be moved to another topic and a topic under another, and two topics are joined by typing the second one's name. [#440](https://github.com/caseyg/caseyagollan.com/pull/440) [#441](https://github.com/caseyg/caseyagollan.com/pull/441) [#442](https://github.com/caseyg/caseyagollan.com/pull/442)
* The open topic is kept in the address, so a view of the graph can be linked to. Wiki pages are linked and pictured at caseyagollan.com/wiki, not cag.wiki. [#440](https://github.com/caseyg/caseyagollan.com/pull/440) [#422](https://github.com/caseyg/caseyagollan.com/pull/422)

## Stats

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/53fdf0ae-2981-43b2-8e48-6aaf5a6e253f.webp" alt="The stats page on a phone: a table of posts, days with a post, words, words per post, and the share with pictures, on Mastodon and on Bluesky, over 30 days, 1 year and all time, with a box over the chart for November 2026 listing 24 of my posts, 74 likes and reposts, and the first lines of five posts."><figcaption>A month's bar, naming its posts.</figcaption></figure>

* [/posts/stats/](https://caseyagollan.com/posts/stats/) counts my posts over 30 days, a year and all time: posts, days with a post, words, pictures, and how many went to Mastodon and Bluesky, with charts by month and tables of types and tags. The figures are worked out in the browser, so "30 days" is true between builds. After [Unsung's dashboard](https://unsung.aresluna.org/_dashboard/). [#419](https://github.com/caseyg/caseyagollan.com/pull/419)
* The figures are about my own posts. Likes and reposts of other people's are charted beside them and never counted as my writing. [#425](https://github.com/caseyg/caseyagollan.com/pull/425)
* Hovering over a bar names the posts behind it, and a click opens that month in the archive. [#435](https://github.com/caseyg/caseyagollan.com/pull/435)
* When I'm signed in, a people page shows whose posts I like, repost and answer. Accounts and domains that belong to one person can be grouped under one name, with suggestions where a handle matches, and renamed or added to from the row. Visitors get none of it. [#427](https://github.com/caseyg/caseyagollan.com/pull/427) [#431](https://github.com/caseyg/caseyagollan.com/pull/431) [#432](https://github.com/caseyg/caseyagollan.com/pull/432)

## Writing

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/c3870ec9-df0c-4931-ae05-2ebcca6f0c39.webp" alt="The rich editor with a picture selected, floated to the right of two paragraphs, and a bar above it reading Full, Right, Narrow, Alt text and Remove, with a caption typed underneath."><figcaption>A picture set to Narrow.</figcaption></figure>

* Pasted Markdown becomes formatted text in the rich editor, and posts that mix Markdown spellings open in it. [#408](https://github.com/caseyg/caseyagollan.com/pull/408) [#415](https://github.com/caseyg/caseyagollan.com/pull/415)
* A selected picture has Full, Right and Narrow layouts. Right-clicking a picture makes it the article's main image, shown above the title and whole in the feed. [#416](https://github.com/caseyg/caseyagollan.com/pull/416) [#430](https://github.com/caseyg/caseyagollan.com/pull/430) [#433](https://github.com/caseyg/caseyagollan.com/pull/433) [#439](https://github.com/caseyg/caseyagollan.com/pull/439)
* The composer and the post editor save in the browser as I type. [#412](https://github.com/caseyg/caseyagollan.com/pull/412)
* Composer drafts are Markdown files with front matter, named by the day they were started, the same shape my other apps write. [#418](https://github.com/caseyg/caseyagollan.com/pull/418)

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/28dba8ae-2671-4b51-ac21-d3f755c5d6b5.webp" alt="The composer on a phone with its options panel open: Format with Markdown, Plain text and HTML, a Markdown source switch, Slug set to From the title, and Published set to Now, above the row of icons and the Mastodon and Bluesky pills."><figcaption>Post options.</figcaption></figure>

* The post options panel is redrawn as plain rows: format, Markdown source, slug and date. Markdown is the format for every post type unless I say otherwise on the account page. [#410](https://github.com/caseyg/caseyagollan.com/pull/410) [#400](https://github.com/caseyg/caseyagollan.com/pull/400)
* The post type menu changes a post's type and keeps what was typed, asking first when something would be lost. [#330](https://github.com/caseyg/caseyagollan.com/pull/330)

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/9c42b268-805e-41b3-b9b7-6bbcc3630b29.webp" alt="A dialog over the post editor asking Delete this post? and saying that Notes toward a slower web will be deleted, with Cancel and Delete."><figcaption>Deleting asks first.</figcaption></figure>

* A published post can be deleted from its edit page, under ⋯. [#414](https://github.com/caseyg/caseyagollan.com/pull/414)
* The picture zoom closes when its picture leaves the page. [#438](https://github.com/caseyg/caseyagollan.com/pull/438)

## Sending

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/80b4794f-748d-45d6-bc7e-297c5695235a.webp" alt="The Sending part of the account page on a phone: a switch reading Send Webmentions and social copies when a post is published, turned on, and a queue of three posts, one waiting for Mastodon and Bluesky, one retrying two Webmentions, one that couldn't be sent after 20 tries."><figcaption>The switch, and what is waiting.</figcaption></figure>

* "Also post to" sends again. Automatic delivery had been off since early November, so posts published and nothing went out. It is now a switch on the account page, with the queue of what is waiting or failed and templates for the social copies. [#397](https://github.com/caseyg/caseyagollan.com/pull/397) [#399](https://github.com/caseyg/caseyagollan.com/pull/399)
* Social copies keep their lists, quotes and line breaks. [#411](https://github.com/caseyg/caseyagollan.com/pull/411)
* Pushing to the content repository publishes without waiting on the site's tests, after one failing screenshot test held everything up. [#394](https://github.com/caseyg/caseyagollan.com/pull/394) [#396](https://github.com/caseyg/caseyagollan.com/pull/396)
* Account settings are grouped into Posting, Saves, Chat and Security, and the sign-in pages are a centred card. [#339](https://github.com/caseyg/caseyagollan.com/pull/339) [#409](https://github.com/caseyg/caseyagollan.com/pull/409)

## Posts

* Posts inside a rolled-up thread show their own counts of replies, likes and reposts. [#406](https://github.com/caseyg/caseyagollan.com/pull/406)
* A quoted post whose author has opted out of public display is shown as a link card. [#407](https://github.com/caseyg/caseyagollan.com/pull/407)
* Favorites and reposts sit side by side on a post. [#434](https://github.com/caseyg/caseyagollan.com/pull/434)
* A tab that is come back to after a deploy loads the page again, where it used to go unstyled. [#370](https://github.com/caseyg/caseyagollan.com/pull/370)
* Live cursors and cursor chat are removed from every page. [#417](https://github.com/caseyg/caseyagollan.com/pull/417)

## Tables

<figure class="align-right"><img src="https://files.caseyagollan.com/publishing/2026/12/173406e5-8bb5-4272-be75-f31a3ec45a52.webp" alt="A table with two large cards, First and Second, and a bar along the bottom with a play button, a slider part way along, the time Nov 29, 11:55 AM, and Restore."><figcaption>A table's history, part way back.</figcaption></figure>

Most of the last week of November went into tables, before they left.

* The toolbar is four small parts: tools, a view bar, a bar that floats above the selection with Duplicate, Delete and ⋯, and a document menu by the name. Add is a round button in the corner, and a zen switch hides the lot. [#331](https://github.com/caseyg/caseyagollan.com/pull/331) [#349](https://github.com/caseyg/caseyagollan.com/pull/349) [#352](https://github.com/caseyg/caseyagollan.com/pull/352) [#354](https://github.com/caseyg/caseyagollan.com/pull/354) [#362](https://github.com/caseyg/caseyagollan.com/pull/362) [#387](https://github.com/caseyg/caseyagollan.com/pull/387) [#395](https://github.com/caseyg/caseyagollan.com/pull/395)
* Areas stack what is in them in a row or a column, nest to any depth, and show a mark where a drop will land. [#355](https://github.com/caseyg/caseyagollan.com/pull/355) [#360](https://github.com/caseyg/caseyagollan.com/pull/360)
* Each table keeps its history, to play back and restore from. [#363](https://github.com/caseyg/caseyagollan.com/pull/363)
* Calls: voice and video on a table, with shared editing and voice notes for everyone on it, invitations to view or edit, and following another person's view. [#402](https://github.com/caseyg/caseyagollan.com/pull/402) [#403](https://github.com/caseyg/caseyagollan.com/pull/403) [#404](https://github.com/caseyg/caseyagollan.com/pull/404)
* Pictures crop, quotes are drawn as clippings of their page with handles to choose the words, a selected link has a Screenshot button, and a PDF's pages are set down as they are drawn. [#350](https://github.com/caseyg/caseyagollan.com/pull/350) [#351](https://github.com/caseyg/caseyagollan.com/pull/351) [#353](https://github.com/caseyg/caseyagollan.com/pull/353) [#364](https://github.com/caseyg/caseyagollan.com/pull/364) [#375](https://github.com/caseyg/caseyagollan.com/pull/375)
* Pieces lists the links in a social post, a clipping or an Are.na block, joined by an arrow to the block they came from. The Add menu searches Readwise, merges a link saved in several places, shows results as they are found, and follows the selection. [#347](https://github.com/caseyg/caseyagollan.com/pull/347) [#348](https://github.com/caseyg/caseyagollan.com/pull/348) [#356](https://github.com/caseyg/caseyagollan.com/pull/356) [#359](https://github.com/caseyg/caseyagollan.com/pull/359) [#373](https://github.com/caseyg/caseyagollan.com/pull/373) [#376](https://github.com/caseyg/caseyagollan.com/pull/376) [#377](https://github.com/caseyg/caseyagollan.com/pull/377) [#378](https://github.com/caseyg/caseyagollan.com/pull/378) [#383](https://github.com/caseyg/caseyagollan.com/pull/383) [#393](https://github.com/caseyg/caseyagollan.com/pull/393)
* Lines are plain by default, a Camera choice says whether the view follows chat and voice edits, tags live under ⋯, and the right-click menu is only the site's own. [#384](https://github.com/caseyg/caseyagollan.com/pull/384) [#385](https://github.com/caseyg/caseyagollan.com/pull/385) [#389](https://github.com/caseyg/caseyagollan.com/pull/389) [#405](https://github.com/caseyg/caseyagollan.com/pull/405)
* Tables that crashed Safari on an iPhone were arrows saved far from where they were drawn. Large tables stopped redoing whole-table work on every move. [#390](https://github.com/caseyg/caseyagollan.com/pull/390) [#391](https://github.com/caseyg/caseyagollan.com/pull/391)
* Voice notes are kept as chats, a table's own chats come first, and a chat's page shows where it has been. [#327](https://github.com/caseyg/caseyagollan.com/pull/327)

<figure class="align-right narrow"><img src="https://files.caseyagollan.com/publishing/2026/12/a59b81e5-70f6-47f3-b287-1f2d967a1bd1.webp" alt="The front page of sandtable.place on a phone: Links, pictures, posts and bookmarks, set out on tables to see side by side, alone or together on a call, a search box, and an invitation to sign in."><figcaption>Where tables live now.</figcaption></figure>

* Then tables moved out. They are their own site at [sandtable.place](https://sandtable.place), and this one is back to posts, books and a wiki. [#428](https://github.com/caseyg/caseyagollan.com/pull/428)

## Saved pictures

* The site keeps its own copies of the pictures in my saves, named by their contents, so a picture outlives the page it came from. Large ones are streamed to the bucket a piece at a time. [#335](https://github.com/caseyg/caseyagollan.com/pull/335) [#338](https://github.com/caseyg/caseyagollan.com/pull/338) [#343](https://github.com/caseyg/caseyagollan.com/pull/343)
* Reading the words in those pictures carries on past a rejected picture and takes up to 96 at once. Likeness is worked out 48 at a time, with a count of how far it has got and what it costs. [#329](https://github.com/caseyg/caseyagollan.com/pull/329) [#332](https://github.com/caseyg/caseyagollan.com/pull/332) [#334](https://github.com/caseyg/caseyagollan.com/pull/334) [#337](https://github.com/caseyg/caseyagollan.com/pull/337) [#340](https://github.com/caseyg/caseyagollan.com/pull/340) [#345](https://github.com/caseyg/caseyagollan.com/pull/345)
* Pictures that couldn't be fetched are looked for again and listed, and a slow host no longer holds up the rest. [#333](https://github.com/caseyg/caseyagollan.com/pull/333) [#336](https://github.com/caseyg/caseyagollan.com/pull/336) [#341](https://github.com/caseyg/caseyagollan.com/pull/341) [#367](https://github.com/caseyg/caseyagollan.com/pull/367) [#371](https://github.com/caseyg/caseyagollan.com/pull/371)

## In progress

* Customizing the Bluesky and Mastodon copies and writing threads from the composer. [#413](https://github.com/caseyg/caseyagollan.com/pull/413)
* People and stats tables that fit a phone. [#443](https://github.com/caseyg/caseyagollan.com/pull/443)
