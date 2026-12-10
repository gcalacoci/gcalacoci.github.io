---
title: "Moving my second brain from git into Postgres"
date: 2026-12-10T16:00:00+01:00
description: "My Claude Code agents kept a second brain in markdown files under git. It broke under concurrent writes, so I moved it into Postgres with pgvector: why, how the move went, and what it changed."
categories: [ai, engineering]
tags: [claude-code, ai, postgres, pgvector]
---

Everything started because I created a dashboard for the job search. Nothing fancy, at least initially, a Kanban-like board with job posts in different columns representing their status: to apply, applied, to discuss, etc.
The first versions read the job "cards" directly from the md files in the second-brain.

Yeah, I know, it's rough and not really elegant, but it worked, especially as a visual snapshot of the status of my job search journey.

Then I decided to actually use the board to act on the cards, like approving a card for the "to apply" queue.
There is a reasoning behind this: my system like most of the "find a job" systems that are open and available to everyone like `career-ops` or `AIHawk` are basically chat based. Which is generally fine but I was starting to consume a TON of tokens just reviewing the job cards in chat as, every chat was re-reading conversation. I already had in place token saving techniques, but avoiding the chat for simple actions like "reading the posting analysis on the board and decide to apply or not to it" seemed like a good idea for reducing chat interactions hence tokens consumption.

That's where the pain started. As I said, the second brain, and basically git, were responsible for the consistency of the dashboard at this stage, which was ok-ish for just reading. Adding active actions on card, raised the bar of complexity. Tbh it was almost working in the beginning. It was painfully slow but working. But as I was getting faster and more efficient at using my board things went south.

One day a button on my job dashboard crashed halfway through a write: it had written an index file and not yet committed it. From then on every action on a job card failed with "application pages have edits from another writer". Ouch. To be honest, the system was too fragile and absolutely terrible at concurrency. It was fixable, sort of easily, but it was becoming a recurring issue. A really frustrating one.
I had already executed a move to Postgres for certain parts of the job-search-related tasks, and the frustration with the dashboard and with an md-based brain in general made me decide, on the spot, that I wanted the whole brain on the database, not only some parts. And with pgvector for searches.

## Just in case someone needs to see this plainly written: Git and MD files are not a database

Over 14 days the repository took 2,775 commits, about 198 a day. Up to a quarter of them were generated files, such as index pages that get rewritten whenever anything changes. Agent sessions and cron jobs write to the same working tree. Their commits race each other, and "cannot lock ref" became a message I recognised on sight.

Reading costs too. Over four days in November, file reads made up 32% to 40% of the tool output in three of my agent sessions. An agent that wants one section of a page reads the whole page. A typical call in those sessions already carried 164k to 174k tokens of context, so I count even modest savings.

To everyone that got here and is thinking: "you should have started with a database from the beginning". Yeah I thought the same thing. Just consider that this was initially just a visualization tool and a side-project, and with that in mind a db was just an overkill and a duplication of data that was already stored in md format. Things changed, needs changed which led us to the next point.

## Then you want a database

I went back and forth with my "innovation" session, which is responsible for helping me make the whole system better.
It's worth noting that until then the innovation session, and all the sessions in general, pushed back on the idea of moving the brain into a database, for several reasons: native support for md files in agents, ability to do quick local searches with `qmd`, the fact that the whole world uses md-based brains and seems happy with them... and so on.

The problem here was that the continuous stream of info coming from job postings, analysis of jobs, applications etc. was making the documents grow. And the folder-based organization of the second-brain was not good enough.
Sessions were starting to drift more often and consume more context reading multiple files at once for a simple task.

Now, call me old-fashioned, but... md files are nice and human-readable and all. But when the data grows, **you want a database**. Period.

In addition, the option of using pgvector, which adds a more precise and refined way to search and store data was interesting.

## The database is your new Truth.

I wanted Postgres as the source of truth from the start, and the reasoning is simple: this is what databases do.
Plus was really giving me the itch knowing that part of my "truth" was on a database and another part on files. Consolidating seemed like a good idea.

Every write becomes one transaction with a version check, and it records who wrote it and why. A second writer gets "version changed, re-read" and nothing merges silently. Code, rules, hooks and skills stay in git, because Claude Code loads them from disk. A read-only Markdown export stays as a safety net if I ever need to rebuild the DB from scratch.

The one piece of prior art I found was Logseq, which moved from Markdown files to a database. Its users report that there is no way back and that git cannot merge the database. I found nobody who had moved a git-based knowledge base into Postgres and written about it afterwards. I'm treating the export and a switch back to files as part of the design, not as an afterthought.

## Measure before picking

I wrote 20 questions and their expected pages before running anything. The test corpus was the public part of the brain: 1,918 pages, split into 11,941 chunks. The score is hit@5: whether the right page shows up in the top five results.

| Method | hit@5 | Time per search |
|---|---|---|
| pgvector | 13/20 | about 12 ms |
| qmd (in use) | 7/20 | 248 to 287 ms |

Both the questions and the expected pages came from the same system, and plain-language questions favour vector search over keyword search. Four questions failed with every method. So I read this as a hint that vectors are worth it, not as proof that they are better.

Embedding the whole corpus took 17 seconds on a GPU desktop and 43 minutes 49 seconds on a 12-thread laptop CPU. Running the embedding on the 2-core container I would host the database in, would have required 4 to 4.5 hours there.

## The Grand Council of the Sessions and the review of the plan

I called a council (you can read more about it in my blog post here: https://gcalacoci.com/posts/letting-my-claude-code-sessions-argue/) and each Claude Code session that uses the brain reviewed the plan for its own area. They caught things the innovation session and I missed in our first draft. As an example: the session that runs the dashboard pointed out that the dashboard's Undo button works by reverting a git commit, so the plan kept the file render and the commit until Undo had a database equivalent. For the sake of simplicity I'm not going into further details here. I'm just going to say that with some back and forth in the end we had something that looked like a plan and was executable in a couple of days.

I'm just going to add that the moment when all the sessions agreed that the database was a good idea was extremely satisfying. 

## How the move went

The writes moved one area at a time, each with a switch, a drift check and a way back, the same way I moved the job data earlier. Application pages and the shared tracking pages went first. Session notes, reports, the knowledge pages, the source summaries and finally the drafts followed right after. One bug needed an emergency fix on the second day: creating a new application page failed. Nothing needed a rollback.

On December 10 the brain in a db went live using Postgres 18: 2,009 pages, 1,059 source documents, 15,805 sections and 1,968 links. All 156,387 chunks have an embedding. A hot standby streams to another machine, Barman takes the backups, and a read-only Markdown export goes to its own git repository every hour.

Under the hood it is plain Postgres. Each page is a row, its sections and links are rows too, and every change adds a row to a versions table, so every page keeps its history. For search, each text is cut into windows of 500 characters that overlap by 100, and each window gets a 384-dimension vector from a small multilingual model (I need support for Italian too), paraphrase-multilingual-MiniLM-L12-v2. The vectors live in pgvector with an HNSW index on cosine distance, at pgvector's default settings. Most of the 156,387 chunks aren't pages: 88,934 come from my chat transcripts, 60,192 from pages, and the rest from job records, CVs and cover letters. New text gets its vectors from a background job on a small CPU-only container.

Agents reach all of this through a small set of command-line tools, not an MCP server. That was a question of order, not a verdict: was easier to convert the existing command-line tools first. An MCP can eventually come later if needed.

One brain now serves every machine on my home network. The database runs in a small container in my homelab on a low power mini-pc with Proxmox.
As said earlier the initial bulk embedding of the whole brain was not doable on the database container, so it happened on my desktop machine with a 8gb GPU, I added then a small container running a service for re-embed only what changed. Every write to a page sends a notice from the database. A listener waits for the writes to stop, cuts the changed pages into windows again and re-embeds only the windows whose text changed. In the week to 10 December the listener woke up 541 times, about 77 a day. A typical wake-up re-embedded 9 windows and was done in about a second. Added up, the whole week cost the container about 77 minutes of work, around 11 minutes a day, for 31,674 windows. Chat transcripts go through the same steps once an hour, and a nightly pass catches anything the listener missed.

Agent sessions on that desktop Windows machine read and write the same pages through the same command-line tool as the ones on my main Linux machine, each with its own database login. Before, every machine had its own clone of a git repository where the "brain" was saved. It was a risky setup prone to split brain situation. The database listens only on the home network, and when I'm away I reach it through Tailscale.

The same database now holds a vector searchable copy of my chat transcripts, the agents memory notes and the job logs.

## Search performances

I had left one question open: how was Postgres performing compared to the previous system? On an initial test with 36 questions, hybrid search found the right page in the top five 18 times, vectors alone 14, Postgres full-text 12, and the keyword tool I used before 10 (on the markdown pages). Postgres full-text alone was enough to beat `qmd`, needless to say that after this test it was dismissed.

It's worth noting that tools like `qmd` allow you to vectorize the md brain... but my agent architecture lives in my Linux box with an Intel N150 CPU with 4 cores no GPU and 12gb of ram... so vectorizing on that machine continuously was a no-go.
It was also less fun as a solution.

Hybrid search runs two different searches on the same question and merges what they find. The two are good at different things. Vector search compares meaning: a question about "restoring yesterday's data" can find a page about point-in-time recovery even if they share no words. Full-text search compares words: it would find the page that contains `pg_read_file` or a tool's exact name, which a vector of a 500-character window can blur. In the test, the full-text side was Postgres's own `tsvector` search with the English configuration, and a page matched if it had any of the question's words. Each search returns a ranked list, and reciprocal rank fusion merges the two: a page scores 1/(60 + its position) in each list, and the scores add up. Only the positions count, not the raw scores, so the two methods don't need comparable numbers. A page near the top of both lists comes first, and a page only one method found can still reach the top five if that method ranked it high.

In the 14 days before the move the repository took about 198 commits a day. In the week from 27 November it took about 46 a day, because pages are now rows and only code, rules and the export still go through git. The week to 10 December averaged about 27 a day.

## Some numbers and final remarks

I moved partly to save tokens, and reading the brain got cheaper. I ran the same script on the same three kinds of session, for 16 to 19 November and for the week from 3 to 9 December. Reading brain pages, from files before and mostly through the new tool after, made up 25% to 38% of the tool output before the move and 15% to 17% after. Per call, the session that prepares applications read about 60% less brain text, the one that reviews job postings about 15% less, and the innovation session about 10% more. The total context per call got slightly reduced: 177k to 186k tokens, against 164k to 174k.

There is still a LOT of room for improvements, data to normalize and restructure and so on. I'm still catching some sessions and background workers leaning too much on files instead of using the database but I'm slowly fixing it.

Besides the token savings and the advantages described so far it was an interesting learning experience and something fun to continue work on.