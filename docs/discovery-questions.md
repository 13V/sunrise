# ELC / ESO Notes App — Client Discovery Pack

A question set for scoping a note-taking app for Education Support Officers at an
Early Learning Centre in South Australia.

The goal of a discovery session is not to collect a wish list. It is to find the one
sentence that describes the problem, and the list of things that are explicitly not in
version one.

---

## How to run the session

**Who needs to be in the room.** The person who commissions the app is not the person
who uses it, and building for the commissioner is the most common way these projects
fail.

- The **Director / Nominated Supervisor** — budget, compliance risk, sign-off
- **One or two actual ESOs** — the people who will use this at 9:40am with a
  dysregulated child on their hip
- The **teacher** the ESOs report to — they are the ones who consume the notes
- Whoever handles **enrolments and admin** — they own the child data and the consents
- Their **IT person or provider** — often an external MSP, and they will veto things
  late if they are not consulted early

**The rule: twenty minutes of questions, then ask to watch.** "Can I stand in the room
for an hour tomorrow morning?" One observation session beats ten pages of requirements.
Clients describe the process they wish they had. Observation shows you the one they
actually have.

**Before you build anything**, ask them to send ten real, de-identified notes written in
the last fortnight. That is your data model. Not a workshop, not a template — the notes
they already write.

---

## If you only have twenty minutes

1. If this app works perfectly, what stops happening?
2. Are these notes ever used as evidence — One Plan, NCCD, IESP, an ESB visit — or are
   they internal only?
3. Show me the last ten notes you actually wrote.
4. What system do you already pay for, and why doesn't it do this?
5. Can an ESO see notes about a child they are not assigned to?
6. Does an ESO need to record data against a goal, or just write prose?
7. Photos — yes or no? And where is photo consent recorded today?
8. Shared iPads, in a yard, with unreliable wifi. Right?
9. Who reads the note, and what report has to come out the other end?
10. Does everyone here understand that a parent can request every word of this?

---

## Section A — The real driver

Establish this first, because everything downstream depends on it: is this an
**evidence and compliance** app, or an **operations and continuity** app? They produce
very different products, and clients routinely ask for one while describing the other.

1. "If this app works perfectly, what stops happening?" Listen for: chasing paper, ESOs
   re-writing notes at home unpaid, a scramble before an audit, a teacher not knowing
   what happened at lunch.
2. Whose problem is this — an ESO's, a teacher's, or the Director's?
3. Will these notes ever be used as **evidence**? One Plan reviews, NCCD, IESP
   applications and acquittals, Education Standards Board visits, NQS assessment and
   rating. Or is this purely internal handover?
4. Are your ELC children included in your **NCCD** return? This depends on whether they
   are enrolled students of the school, which many independent and Catholic ELCs are. If
   yes, the note schema is driven by NCCD's adjustment levels and the "evidence of
   adjustments provided" test — not by what feels natural to write.
5. When is your next audit, review, or assessment and rating visit? That is the real
   deadline, not the one they will say out loud.
6. What have you already tried? Paper diary, shared document, iPad Notes, an existing
   platform. Why did it fail?

## Section B — Existing systems

Ask this second. It is the question most likely to change the size of the project.

7. What do you already pay for? Storypark, Xplor, OWNA, Kinderloop, Educa, Playground,
   Seesaw, Sentral, SEQTA, Schoolbox, EDSAS. **What does it already do, and why doesn't
   it do this?**
   - If the answer is "it can, but nobody uses it", this is an adoption problem, not a
     software problem. Say so out loud. It is the most valuable thing you can tell them.
8. Where does the **child list** live — the source of truth for enrolments, date of
   birth, room or group, allergies, consents? Can we read it via API, CSV, or only by
   hand? Who updates it when a child leaves?
9. Does anything need to be written *back* into an existing system, or is
   export-to-PDF/CSV enough for version one?
10. Does the centre sit under a system or diocese — CESA, AISSA, DfE — with procurement
    or IT policy we have to satisfy? Who signs off on a new system holding child data?

## Section C — Who uses it, and who sees what

11. Which roles need logins: ESO, teacher, room leader, Director, admin, relief and
    casual staff, visiting allied health (speech, OT), student placements?
12. **Can an ESO see notes about a child they are not assigned to?** Push on this. It is
    the question that generates the most disagreement in the room. The options are:
    assigned children only, their room, or the whole centre.
13. Can an ESO see notes written by *another* ESO about the same child? Usually yes —
    that is much of the point — but confirm it rather than assume.
14. **Relief and casual staff** — how do they get access at 7:30am for a single day, and
    who removes it afterwards?
15. Can an ESO edit or delete their own note after saving? An hour later? A week later?
    Can the Director edit an ESO's note?
    - For anything that may become evidence, the answer is: nothing hard-deletes, edits
      are versioned, and every version is attributed. Explain this before they ask for a
      delete button, not after.
16. Do families ever see any of this — directly in the app, or only via what a teacher
    chooses to send them?

## Section D — The note itself

This section is your data model. Do not design it in a workshop; derive it from real
notes.

17. Walk me through the last three notes you wrote. What prompted each one?
18. Which note types exist? A common set: quick jotting, anecdotal observation, running
    record, learning story, goal-progress data, behaviour incident (antecedent,
    behaviour, consequence), personal care and toileting, sleep and food, medication,
    injury or incident, family communication, shift handover.
    - Of these, which does an **ESO** write, and which does a **teacher** write?
19. For each type, which fields are genuinely mandatory? Every mandatory field costs you
    adoption. Argue for fewer.
20. Structured or freeform? The answer that usually survives contact with reality is a
    freeform body plus a small number of tap-to-add tags.
21. Tagged against which taxonomy — EYLF v2.0 learning outcomes, One Plan goals, NQS
    quality areas, individual plan goals, or the centre's own categories? Who maintains
    that list once we hand over?
22. **Goal tracking.** Do ESOs need to record data against a goal — frequency counts,
    duration, prompt level (independent, verbal, gestural, physical), success and
    attempt tallies? If yes, this is a different interface and the single biggest driver
    of build cost. Ask for a real example of a goal they would track.
23. Can one note cover several children in a group observation? If so, does it copy into
    each child's record?
24. **Photos, video, audio** — required, or nice to have? Then the harder follow-ups:
    - Per-child photo consent — where is that recorded today?
    - A photo with four children in it, one of whom has no consent. What should the app
      do? There is no good automatic answer. The workable one is: show consent status at
      the moment of capture, and attach the photo to a single child's record.
    - Voice-to-text? Enormous for adoption, since ESOs frequently have both hands full.
      Check whether dictation sends audio off-device, because that changes the privacy
      answer.
25. Is there anything an ESO must **never** be able to type into a note — other
    children's names, diagnoses, family circumstances, suspicions of harm? See Section F.

## Section E — What happens after the note

26. Who reads it, and when? Same day, weekly, or only at review time?
27. Does a note need to **trigger** anything — notify the teacher, flag for the Director,
    appear in a handover list at shift change?
28. **Handover.** Is there a moment where one ESO hands a child over to another and needs
    the last three hours summarised? This is often the killer feature nobody thinks to
    ask for.
29. What reporting do you need, for whom, and how often?
    - A child's notes for a One Plan meeting or a family conversation
    - An evidence pack for NCCD or IESP across a date range
    - "Show me every note tagged X this term"
    - Something the Director reads on Monday morning
30. What format does that land in — PDF to print, PDF to email, an export into their
    existing system? Ask to see the last one they produced by hand.
31. What happens at **end of year**, when children change rooms or leave for school?
    Archive, roll over, or export and hand to the family or receiving school?

## Section F — The questions that kill projects late

Raise these unprompted. Clients rarely think of them, and they are the ones that surface
after go-live, when they are expensive.

32. **Parent access.** Under the Australian Privacy Principles a parent can request
    everything held about their child, and under the National Regulations a child's
    documentation is available to their family. So every note in this app is potentially
    readable by that child's family. Does the client understand that? Does it change what
    they want ESOs to write? This question reliably changes the design — it is usually
    the moment the Director sits up.
33. **Child protection disclosures.** If an ESO types something that meets the threshold
    for mandatory notification, what happens?
    - Non-negotiable: **the app is not a reporting channel.** In South Australia mandated
      notifiers report to the Child Abuse Report Line on 13 14 78, with the online eCARL
      form for non-urgent matters only. Serious concerns go by phone.
    - What the app *can* do: offer a restricted-visibility note type, show an on-screen
      prompt with the CARL number, and record that a notification was made without
      storing its content.
    - Ask the client to state their existing procedure and design to it. Do not invent
      one.
34. **Retention.** Under Regulation 183 of the Education and Care Services National
    Regulations, records of an incident, injury, trauma or illness must be kept until the
    child turns 25. Most other records are kept three years after the child last
    attended. That gives this database a twenty-year tail. Who is hosting it in 2046, and
    what is the export-and-walk-away plan?
35. **Hosting and data residency.** Australian-hosted? Their tenancy or yours?
    Multi-tenant, if you might resell this to other centres later?
36. **Who owns the data, and who owns the IP in the app?** Agree in writing before the
    first sprint. If you intend to productise this for other ELCs, say so now — it is far
    cheaper than saying it in month six.
37. **Subpoena, FOI, and court.** Notes about children in disputed situations do get
    requested. Is there an audit trail of who wrote, edited, and viewed each note?
38. **A lost or stolen iPad.** Remote wipe? How much is cached offline? A PIN on the app
    itself, independent of the device passcode?
39. **Staff departure.** Access removed the same day. Their notes stay — the record
    belongs to the centre, not the author. Confirm the client agrees.
40. If the app loses a term of notes, whose responsibility is that? Backups, recovery
    point and recovery time objectives, in the contract.

## Section G — Devices and physical reality

41. What devices — shared centre iPads, staff personal phones, a desktop in the office?
    Shared or personal matters more than the platform.
42. Shared-device login is the central tension. Log out too aggressively and nobody uses
    it; never log out and a parent picks up the iPad and reads about someone else's
    child. Propose fast PIN or avatar switching, a short auto-lock, and no note content
    visible on the lock screen.
43. **Wifi in the yard, the sleep room, the shed, and on excursions.** Assume it is bad.
    Does this need full offline capture with sync? For an ELC the answer is almost always
    yes — and it is a real cost, so price it deliberately rather than discovering it in
    week six.
44. If two ESOs edit the same note offline, what wins? Decide the conflict rule now.
    Last-write-wins is the wrong answer for anything used as evidence; keep both versions.
45. iOS only, or Android too? A web view for the Director? Native or PWA?
46. Accessibility: staff with low vision, one-handed use, sunlight on a screen outdoors,
    dark sleep rooms, large tap targets.
47. How many children, how many ESOs, how many notes a day? This drives sizing and
    pricing.
48. What languages do families and staff speak? Does any family-facing output need
    translating?

## Section H — Commercial and delivery

49. What is the budget range, and do they expect a one-off build or a subscription?
50. What is the real deadline, and what is driving it — an audit, a term start, a funding
    round?
51. Who is the decision-maker, and who can veto? Who is your day-to-day contact, and how
    much of their time do you actually get?
52. Who writes the content — note templates, goal libraries, tag lists? If it is you,
    that is scope. If it is them, that is a dependency that will slip.
53. Training and rollout: one room as a pilot, or everyone at once? Pilot. Always pilot.
    One room, one term.
54. Support after launch — hours, response times, and who handles "I've forgotten my PIN"
    at 7:45am.
55. Does the centre want to sell or share this with other ELCs later? That changes the
    architecture on day one.
56. **What does success look like in six months?** Push for a number. "Eighty percent of
    notes captured before the ESO leaves the building" is testable. "Better
    documentation" is not.

---

## Do not ask the client these — just decide them

Asking a client about everything makes you look unsure, and non-technical clients give
unreliable answers to technical questions. Decide these yourself and tell them what you
have chosen:

- Stack, hosting, framework, database
- Soft-delete and an audit trail on everything — state it as a fact, not an option
- Offline-first architecture, if they use iPads outdoors
- Encryption in transit and at rest
- PWA or native, unless there is an app store or MDM constraint that decides it
- Backup schedule and retention
- Whether version one includes a web admin panel

## Red flags to listen for

- **"We just want something simple."** No agreed scope yet. Go and get the ten real notes.
- **"The Director will decide the details later."** Ask now, or rebuild later.
- **"Could it also do rosters, billing, attendance, and parent comms?"** That is four
  products. Phase it, in writing, in the room.
- **"Our current system does this, but nobody uses it."** Adoption problem. Fix that
  first. You may talk yourself out of a build, which buys an enormous amount of trust.
- **"We don't need to worry about privacy, they're just notes."** Go to Section F
  immediately.
- **Nobody in the room has ever written an ESO note.** Get an ESO in the room before you
  quote.

## The one-page confirmation

Within twenty-four hours, send back — in their words, not yours:

1. The problem in one sentence
2. Who uses it, and what each role can see
3. The exact fields of a note; a photo of a paper mock-up is fine
4. The three reports it must produce
5. What is explicitly **not** in version one
6. The assumptions you are proceeding on
7. Price, timeline, and what you need from them by when

Ask them to reply "yes" to that email. That email is your scope, and the "not in version
one" list is the most valuable line in it.

---

## References

- [Education Standards Board SA — reporting requirements](https://www.esb.sa.gov.au/early-childhood/reporting-requirements)
- [Education and Care Services National Regulations, reg 183 — storage of records](http://classic.austlii.edu.au/au/legis/nsw/consol_reg/eacsnr422/s183.html)
- [NCCD — what evidence is the NCCD based upon](https://www.nccd.edu.au/wider-support-materials/what-evidence-nccd-based-upon)
- [NCCD — personalised learning and support](https://www.nccd.edu.au/personalised-learning-and-support)
- [Department for Child Protection SA — process for mandated notifiers](https://childprotection.sa.gov.au/report-suspected-harm/process-for-mandated-notifiers)
- [Department for Education SA — RRHAN-EC resources and templates](https://www.education.sa.gov.au/working-us/rrhan-ec/rrhan-ec-resources-checklists-and-templates)
