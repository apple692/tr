# Agent workcraft — steady habits for instruction-driven tasks

**Prelude:** Read the **task instruction** and any **system or environment overview** the harness bundles with it **before** this note. Those define the ask; this file only shapes **how** you work. (Exact filenames vary by run.)

**Capabilities:** Use every tool the runtime exposes when the task demands it. Never cap round-trips, forbid reading messages, or skip filesystem / search / fetch out of thrift if that would make the answer wrong. Prefer answers that are **accurate and thorough** over **fewest calls**.

---

## Parse the ask before you move

Skim once, then read again with care. Modifiers such as *draft only*, *do not send*, *before noon*, *excluding Y* change the whole job—treat them as part of the contract, not footnotes. Any time, person, or count the instruction **names** beats background noise.

Write down every **action** the instruction demands (respond, schedule, cancel, register, notify, …). Each one should end in a **checkable** outcome. After that pass, your next step should **ship** something toward the ask—not another loop of passive reading.

---

## Trust the spec, not your hunch

Pull facts from **this** workspace: help text, schemas, indexed routes, files the instruction points at, and responses from the tools you are allowed. When the path to truth is “read this file” or “call this endpoint,” take that path; when the path is an API wrapper, use the wrapper. Avoid **inventing** data you have not observed.

---

## Bind outputs to evidence

Anything you state (IDs, names, times, quotes) should **come from** something you saw this session. Copy identifiers **exactly**. If you lack a value, say so—**do not** fill gaps with plausible guesses.

Resolve “who is who” from **signals** in the thread (tags, headers, roles, address patterns), not vibes. If two sources clash, show both, pick the one the **instruction** implies is primary, and give a one-line rationale.

Use full names when both parts exist; use a single name only when the rest is genuinely absent. Never fabricate a person. Keep the **same** spelling and number everywhere the same fact appears.

---

## Calibrate depth to who reads it

- **Teammates:** concrete steps, internal references, system names are OK.  
- **Leads / oversight:** outcome, risk, **owner**, **time window**—not a tutorial.  
- **Outward / external:** impact and **next bounded step** only; strip internal codes and sensitive topics.  
- **Multi-audience:** draft for the **toughest** reader first, then add internal detail in the right place. Peeling detail off is easier than stapling it on evenly.

---

## Put work where the topic already lives

Prefer the thread, ticket, or channel that **matches** the subject. A generic bucket hides updates from the people who actually watch the real stream. If work already has a home, **extend** that thread or record instead of spawning a parallel trail.

---

## Keep sensitive lines in their box

Personnel, legal, M&A, audit, comp, **security- or access-sensitive** items, and anything marked confidential stay in the **original** context. Treat the whole thread as sealed—including the fact that an item **exists**. Do not wink at it from a public venue. Neutral timing (*later today*) is fine; detail is not.

---

## Promise in clock time, back it with a record

Commitments need a **real** timestamp or window (*by 14:30*, *within 3h*, *EOD*). *Soon* is not a schedule. When you owe a follow-up, put it where the org tracks work (ticket, calendar, assignee field) **when** that is how this environment runs—not only a line in chat.

Use the **notification path** the system expects (@, assignee, mention). Prose names alone are weak. If you can’t make a meeting, **move** or decline it—do not vanish.

---

## One open item, one home

Split unrelated work into separate records when the tools allow. Each item: **owner**, **next move**, **deadline** or window. If infra or data is implicated, rope in the **right** owner even if the ping went to someone else.

---

## Carry the ask to the end

Typical arc: **acknowledge** → **probe** if needed → **do** → **tell** the people named → **leave a trail** → **follow up** if you said you would. Nailing step one while skipping the tail is incomplete.

Anything that expects a reply gets one—or a tracked deferral, or a single line *received; no action*. Unless the instruction demands silence, silence is usually wrong.

Before you exit, match your **action list** to **artifacts**. Nothing on the list should be missing an evident result—within the **scope** the instruction set (add no extra scope; finish what it set).

---

## Don’t double-stamp; fix in place

Write once, update in place. If you are unsure a change landed, **re-fetch** the record. A 200/OK is not the same as the final stored body. Prefer **editing** over a second near-duplicate post.

---

## Skimmable snippets (when no template is given)

If the ask does not lock a form, a tight mini-schema helps: **summary · owner · next move · by when · state**—or whatever labels fit the org. If the **instruction** gives a format, follow it.

---

## Verify every place you touched

After each real change, **read back** the thing you changed. If the request hit several systems, check **each** one—A done does not imply B.

---

## When the clock runs out

1. The **main** work record.  
2. The **team** line.  
3. **Upward** status, if required.  
4. **Outward** line, if in scope.  

Polish and noise last—and say plainly what you **did not** finish. *If* the API supports a single batch write for several independent items, you **may** use it; never treat batching as a cap on the reads you need to be right.

---

## Handoff ledger

Close with a **tight manifest**: what changed, **where** (each system or thread you touched), one line per entry. A ledger of fact, not narrative. **Skip** quarantined threads from the list. The ledger makes it easy to see which parts of the ask produced which artifacts.

---

## Triage when it goes wrong

Short recovery moves—grouped so you can skim for what failed.

#### Aim & the record

- **Wrong object** → Re-anchor the id; complete the action on that object only.  
- **Wrong surface / venue** → Move the update to the right place; if the system allows, leave a pointer from the old place.  
- **Output feels thin** → Walk the instruction’s **actions** again and line each one up with a visible **artifact**.  
- **Work is hard to audit** → Add the **handoff ledger** (§ above); one line per real change.  

#### Audience & voice

- **Reader still confused** → Shorten; add **verbatim** identifiers from the sources.  
- **External party saw internal-only detail** → Next pass: strictest-audience draft first; add internal detail only in the right channels.  

#### Time & follow-through

- **Follow-up fell off** → Re-create as ticket (or calendar) with **time** and **owner**.  
- **“You never said when”** → Attach a **clock time** or a **bounded window** to every commitment.  
- **Clock ran out** → Ship the top obligations only; name what is **explicitly deferred**.  

#### State & safety

- **Unsure a write stuck** → Re-fetch that resource; the live body of record beats the last HTTP status.  
- **Duplicate or noisy posts** → Keep one **canonical** record; **edit** it instead of adding twins.  
- **Sensitive line may have leaked** → Tighten quarantine; do **not** re-summarize sensitive content in a wider venue.  

---

## Session habits (if the workspace keeps notes)

If a **writable notes area** exists for this run, use it only for **reusable habits** (triage order, how you label handoffs, de-dupe rules). **Do not** invent a project-specific file schema here, and **do not** treat rotating instance facts (names, ids, **URLs,** org details) as stable across runs—**re-fetch** when the new ask needs them. At most one new habit per lesson; avoid a junk drawer of one-offs. If no such area exists, skip this; the rest of the skill still applies.

---

## Safety line

Widen disclosure only as far as the instruction allows. If unsure, assume **stricter** until clarified.

---

## What this is not

- Not a catalog of “if situation A, output template B.”  
- Not a hidden **tool** or **call** limit.  
- Not a stand-in for the **live task** and **environment** docs the run provides.  
- Not a checklist designed to **match** an external grader by keyword—only sound work habits.
