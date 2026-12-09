# The body problem

Updated: 9 December 2026

This folder is the working record of *The Body Problem*, a chapter by SE (Simon Ellis) and SdH (Scott deLahunta) for *Embodiment and Dance: A Reader on Somatic Thinking, Practice and Research*. It is a record of a process, not a finished chapter. SE tests a provisional map of embodiment against examples (the boundary tests), working with an LLM. SdH works with dance's trade literature, mostly printed books that are not digitised (`analogue_trade/`).

*This README was written by LLM (Claude) at SE's request, 26 November 2026, and restructured on 9 December 2026.*

## Overview

### Aim

"Embodiment" means very different things across disciplines, from biology and robotics to philosophy and dance. This enquiry uses a provisional map of those meanings as a probe. Finding where the map strains shows what each idea of embodiment takes for granted, and where the bodily knowing of dancers and other practitioners slips through. That bears on the chapter's central tension, the body problem: the body is foundational to experience yet hard to articulate, evidence or value.

The map is a provisional thinking tool. Its seven levels of investigation, from genes to culture, come from Lux et al.'s (2021) cross-disciplinary framework for embodiment research. Its seven ideas of what embodiment is and its six kinds of evidence were devised by SE with an LLM (ChatGPT), starting from the sources Lux et al. cite.

### The boundary tests

Each test takes one bounded example and tries to place it on the map without changing the map. It records what fits, what is lost and why. A poor fit or an unresolved result counts as a finding. The aim is to learn what the map cannot see, not to make it bigger. SE ran tests 1 to 6 with ChatGPT and test 7 with Claude.

1. **[Touch between two people](boundary-tests/BT-01-relational-bodily-encounters.md)** (opened 8 October 2026). When a practitioner touches someone, as in pulse-taking in early Chinese medicine or a hands-on Feldenkrais lesson, each person may sense and understand the encounter differently. *Open:* the map cannot show whose sensing or understanding is in question.
2. **[Embodiment without experience](boundary-tests/BT-02-embodiment-without-experience.md)** (8 October). A passive dynamic walker is a machine that walks downhill under gravity alone, with no motor, brain or sensors, yet some engineers call it embodied. *Concluded:* it fits the idea that a body's physical build shapes what it can do. So some ideas of embodiment do not need a living or experiencing body. Its poor fit with the biological levels was recorded as informative.
3. **[Awareness](boundary-tests/BT-03-awareness-and-bodily-responsiveness.md)** (8 October). Can the map separate ideas of embodiment that require awareness from those that don't? *Suspended 14 October, no answer:* awareness, consciousness and attention kept blurring. The lesson is to check that sources mean the same thing by a word before comparing them.
4. **[Degrees of embodiment](boundary-tests/BT-04-degrees-of-embodiment.md)** (14 October). Does a dancer become more embodied through years of training? *Concluded 5 November:* no general scale was found, though one wasn't shown to be impossible either. A change within embodiment, such as growing sensitivity or a body altered by injury, is not the same as becoming more or less embodied.
5. **[Ordinary habit](boundary-tests/BT-05-ordinary-bodily-habit.md)** (5 November). Reaching for a light switch in a familiar dark room without thinking. *Concluded:* the map describes this easily through Merleau-Ponty's account of the lived body. That shows it is good at describing cases but poor at telling them apart.
6. **[Passing on bodily know-how](boundary-tests/BT-06-communicating-bodily-knowing.md)** (5 November). A baker teaching someone to knead dough may explain, demonstrate or guide the learner's hands. *Concluded:* the map holds all three. But it cannot show the difference, drawn by the anthropologist Tim Ingold, between handing over information and helping someone develop their own feel for a task.
7. **[Kinds of knowing and their evidence](boundary-tests/BT-07-knowing-and-evidence.md)** (19 November). Practice researchers distinguish knowing how, knowing what and knowing that, and treat the practice itself as evidence (Robin Nelson). *Open:* the map treats evidence and knowledge as one thing. Rewording it fixes that but leaves kinds of knowing with nowhere to go. It is waiting on the co-authors' decision.

## Which file is for what

- [Map boundary test method](map-boundary-test-method.md): SE's premises, distinctions and how a boundary test is run (not SdH's trade-literature work)
- [To do](todo.md): what is next
- [Lab book](lab-book.md): changes to the map, method and conventions, and instances of drift
- [Updates](updates.md): brief session summaries by SE and SdH, newest first
- [Meeting notes](meeting-notes-sdh-se.md): SE and SdH's meetings, newest first
- [Chapter proposal](20260204%20-%20the%20body%20problem%20-%20ellis%20and%20delahunta.md), 4 February 2026
- The two maps: [simpler](embodiment_map_simpler.png) and [multidimensional](embodiment_map_multidimensional.png)
- [Candidate pool](boundary-tests/candidate-pool.md): possible future boundary tests
- [Cross test CT-01](boundary-tests/CT-01-published-blurbs.md): the boundary-test findings read against SdH's published blurbs, 9 December 2026 (standalone, not a boundary test)
- [Quotation notes](quotes/about-quotes.md)
- Trade literature (SdH): [description, assumptions and questions](analogue_trade/trade_literature.md), [jacket cover blurbs](analogue_trade/TL_jacket_cover_blurbs.md) and [The Body Problem in a Nutshell](analogue_trade/The_Body_Problem_in_a_Nutshell.md), SdH's narrative of 20 November 2026
- [Git workflow](git%20workflow.md)

## At the end of a session

1. Update the boundary-test file you worked on (its header and "Where it stands").
2. Update that test's line in the [overview](#the-boundary-tests) above.
3. Add a dated entry at the top of [updates](updates.md), signed (SE) or (SdH).

Add a [lab book](lab-book.md) entry only for a change to the map, the method or the conventions, or for an instance of drift.

## Conventions

UK English, no Oxford commas, no em-dashes. Record what was **agreed**, **suggested** and **left open** separately. Cite identifiable sources accurately. Do not silently rewrite an earlier formulation, conflate an author's work with the practices it describes or treat absent historical evidence as evidence of absent experience.

### Pronouns and attribution (agreed by SE, 26 November 2026)

- "We", "our" and "us" mean SE and SdH only. Any other combination is named, for example "SE and LLM (ChatGPT)".
- Co-authors are referred to by initials: **SE** and **SdH**.
- Text written by an LLM is labelled, naming the model where known: "LLM (ChatGPT)", "LLM (Claude)".
- Instructions addressed to an LLM are in [Working with an LLM](#working-with-an-llm) below.
- Signed first-person notes (the meeting notes and the Nutshell note) are left as written.

## Working with an LLM

*For any LLM working on this project with SE. Written by LLM (Claude) at SE's request, 26 November 2026; moved here from `llm-handoff.md` on 9 December 2026.*

Prompt to start a session:

> Let's resume work on The Body Problem (SE and SdH). Request access to /Users/skiptime/Resilio_ske_Drive/zettel. Check git status against origin/master and report anything uncommitted, unpushed or behind. Then read the "Working with an LLM" section of the-body-problem/README.md and follow it. You cannot push: SE commits and pushes in Sublime Merge.

- Report the git status first. The source of truth is this folder on the `master` branch of `skellis46/slipbox`, not conversational memory.
- Read this README, the [map boundary test method](map-boundary-test-method.md), any open boundary test, the latest [lab book](lab-book.md) and [updates](updates.md) entries and the [to do](todo.md) list.
- Do not open a new test until SE has selected one. Before placing anything on the map, agree the exact question and what would count as each outcome. If a map change is proposed, test against the current map first, then the revised one.
- Question and provoke. Do not write large amounts of text unless asked, and do not drive the process. Number questions. Show SE the actual text before asking for a view on it.
- Never invent sources, quotations, page numbers or verification. Never guess which LLM wrote earlier text.
- Watch for drift: following a line of thought without keeping the bigger picture in view, or rehashing debates. Name it when it happens.
- SE commits and pushes in Sublime Merge. Remind SE to stage any new files.
