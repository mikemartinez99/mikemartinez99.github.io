---
title: "Talking to My Past Self: Building an AI Second Brain"
date: 2026-12-02
categories: [AI]
tags: [AI]
---

## TL;DR

An AI second brain is mostly not AI. It is a consistent folder structure, a handful of templates, and one rules file that tells the AI how to behave. My stack is Obsidian for the notes and Claude for the reading. The setup is simple, but it only works if you feed it good notes.

## Introduction

Recently, I celebrated my two-year work anniversary at the Dartmouth Genomic Data Science Core (GDSC). In the two years I've worked here, a lot has changed about my organizational style, how I orient myself within a project, and how I take notes. A big catalyst for this shift was the constant context switching between multiple projects. Note taking for me back in 2024 looked like a handful of disorganized notebooks. One page had Jane Doe's project notes, and the next page had John Smith's. Another page after that had frantic scribbles about random side-projects. Apart from notebooks, I also relied pretty heavily on documenting my decisions and logic directly in the code. That is still really important, but these paper notes and code comments didn't always answer the questions that came up after the fact: *"Why did I use this threshold again?"* All of this has changed, because I can talk to my past self now with the help of AI.

## What is an AI second brain?

<img src="../img/Dec_2026/second_brain_simple.png" alt="Obsidian plus Claude equals a second brain" style="display: block; margin: auto; width: 80%;" />

One of my favorite movies as a kid was *The Wizard of Oz*, and unironically, my favorite song from the movie was "If I Only Had a Brain." Early in my career at the GDSC, I often had to fumble through old paper notes when someone asked me a question while my brain was focused on other tasks. Sometimes, my answers were only as good as my handwritten notes simply because I couldn't remember what I did 5 months ago, and I didn't document it in my notes well enough. If only I had a *second* brain: one to handle the extra cognitive load needed to juggle and recall information across many projects at once. (Context switching in bioinformatics can be *seriously* draining with the wide variety of technologies, chemistries, tools, methods, etc.)

Fast forward to the age of agentic AI. All of a sudden, this is actually possible!

An AI second brain sounds convoluted, or perhaps like something out of a sci-fi movie, but all it is is a defined folder structure, a few templates, and a set of rules for an AI to follow. The best part is that almost no fancy tech is needed. The stack I've been using is **Obsidian** and **Claude**. If you have been following my LinkedIn page for a while, you'll know that Obsidian changed the game for me.

Obsidian is a free note-taking app that stores notes as Markdown files. Conveniently, AI tools like Claude are really good at reading and writing Markdown. The other benefit of Obsidian is that you can *link* notes to other notes. Over time, you end up with an actual network of notes. If you've ever seen an Obsidian graph before, you know they can get pretty wild, and it's very cool to see them laid out in front of you. Mine is still in its baby stage, but it's growing by the day!

<img src="../img/Dec_2026/graph.png" alt="Obsidian graph view of my vault" style="display: block; margin: auto; width: 80%;" />

## How I Set Up My Vault

For an AI second brain to be worth your time, your notes need some inherent structure. There is no right or wrong way to do this. Just find something that works for you and that you can reliably stick to. Since I work in a core facility, I split my vault into daily notes, client folders, core information, methods, ideas, reading lists, and templates.

Daily notes hold my to-do lists. Client folders hold my current projects. Each client gets a subfolder per project, and a new note goes into that subfolder each time there is a consultation, a results meeting, or a brainstorming session between me and a colleague. Core information holds our lab meeting notes (e.g., new projects coming down the pipe) and notes about dev work (e.g., new pipelines). You get the idea: everything has a place.

<img src="../img/Dec_2026/obsidian.png" alt="My Obsidian vault" style="display: block; margin: auto; width: 80%;" />

## Why Templates?

Structure in this context serves two purposes:

1. It forces you to adopt a note-taking method that you can stick to with minimal friction.

2. That consistency helps your AI interact with your notes more confidently and extract the relevant information.

I use the Templater plugin in Obsidian to set up the notes I need most often. These include initial project consultations, data returns, project updates, you name it. Even my daily notes are templated to sort my to-do list into high, medium, and low priority tasks. Every action item is a checkbox in a known section, so my Obsidian home page can collect all the open ones across the whole vault in one place. The possibilities here are endless, but this method works really well for me. All the time I used to spend formatting notes by hand is now a single keystroke. It's the path of least resistance, and it keeps me accountable.

Why does this accountability matter? A second brain is only as good as the notes you give it. Detailed, robust notes are far more useful than a note called "Untitled.md" that says "Finished analysis today, data looked good!"

## Where Claude Comes In

<img src="../img/Dec_2026/claude_md_anatomy.png" alt="The six sections of a CLAUDE.md file: context, folder map, naming, hard rules, writing habits, output format" style="display: block; margin: auto; width: 80%;" />

Obsidian holds the notes, and Claude reads them. The bridge between them is a single file at the top of the vault called `CLAUDE.md`. Claude reads it at the start of every session, before it touches anything. Think of it as a rule book that explains how Claude should interact with your notes.

Mine has six major sections:

1. **Context:** What is this Obsidian vault for?

2. **The map:** Where each kind of note lives and what to expect in each type of file.

3. **Conventions:** How files are named, and which conventions Claude should follow when it writes an output.

4. **The law:** Claude can never edit anything I wrote. It can only *append* text or write *new* notes, and when it appends, the text goes in a dated callout block that says "Added by Claude (YYMMDD)." It also can't mark my tasks as done or invent results. If no note has the information I'm looking for, it tells me so.

5. **How I write:** This helps Claude pull the important points out of my notes. For example, my decisions and action items often end up buried in my free-form notes instead of under their own headers, so Claude knows to look for them there.

6. **How Claude should write back to me:** This tells Claude *what* my job is, *how* I like it to respond, and *where* its responses should go. It also has Claude tag any uncertain claim as *certain*, *likely*, or *guessing*, so I know which claims to double-check.

## What This Looks Like in Practice

For a large project that has piled up a plethora of results and data iterations, it's good to refresh yourself on the upstream work before a big meeting. With a second brain setup, you can point Claude to your vault (or call Claude directly from inside Obsidian if you have a terminal plugin set up) and say: "Write me a note that covers the last two months of decisions made for this project. Add a list of all the action items we completed. For action items that involved big decision points, pull in any relevant methods notes linked in the project notes." Boom. Now you're ready for the meeting!

## Conclusion

I've always talked to myself, but now I can do it with extra tech (and it's actually useful!)

Jokes aside, none of this is magic. Claude can't remember a decision I never wrote down, and it can't explain a threshold I never justified. If my note says "used 0.5," that is all it can tell me. If my note says "used 0.5 because 0.3 merged two distinct clusters," Claude can tell me months later exactly why we chose it. The AI is the easy part. The real work is writing things down consistently, and templates make that the easy path instead of a chore. Claude just makes all of that writing searchable, so the "why" behind a decision doesn't disappear into a notebook somewhere in the ether. 

## Links

- [Obsidian](https://obsidian.md/): the free, Markdown-based note-taking app that holds the vault.
- [Templater](https://github.com/SilentVoid13/Templater): the template plugin behind my daily notes, client updates, and lab meeting notes.
- [Terminal](https://github.com/polyipseity/obsidian-terminal): runs a terminal inside Obsidian, so I can call Claude without leaving my vault.
- [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks): tracks every `- [ ]` checkbox across the vault and powers the open action item lists on my home page.
- [Homepage](https://github.com/mirnovov/obsidian-homepage): opens my home note every time Obsidian starts.

All four plugins can be installed from inside Obsidian under **Settings → Community plugins → Browse**.

