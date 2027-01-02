---
title: Index
type: index
updated: 2026-12-29
---

# Index

Catalog of every page in the vault: link + one-line summary. Maintained by the agent on
every ingest. Read this first when answering a question, then drill into the pages.

## How to read this vault

- Start here (`index.md`) for *what exists*; `log.md` for *what happened when*.
- `AGENTS.md` is the schema — the conventions the agent follows.
- `inbox.md` is untriaged capture. `journal/` is daily notes. `raw/` is immutable sources.
- `data/` holds the numeric series written only through the tools in `/workspace/tools/`: strength
  sets (`training/sessions.csv`), cardio (`training/cardio.csv`), bodyweight
  (`training/bodyweight.csv`), waist and resting HR (`training/waist.csv`, `training/rhr.csv`),
  protein (`nutrition/protein.csv`), hydration (`nutrition/hydration.csv` + its factor registry),
  the per-food nutrient registry (`nutrition/foods.json`) and activity durations (`chores/`).
  Bodyweight, cardio and protein lived in Yuvomi from 2026-12-09 and **came back on 2026-12-29**
  when it was retired (see [[Yuvomi]]); every series is a local file again. The pages below hold
  the narrative; the series hold the numbers.

## People

- [[Fabiola Papke]] — Keven's wife; physiotherapist, in a phased return to work. Born 1993-06-27.
- [[Sam]] — Keven and Fabiola's dog; Golden Retriever, born 2019-12-06.
- [[Daniela Hophan]] — Keven's mother; Lingenfeld, Pfalz, with [[Walther Hophan]].
- [[Walther Hophan]] — Daniela's husband; relation to Keven unconfirmed.
- [[Heike Pradth]] — Fabiola's mother; lives in Altwarp, Vorpommern.
- [[Hartmuth Pradth]] — Fabiola's father; lives in Altwarp, Vorpommern.
- [[Sven Klein]] — friend; the [[3D printing]] contact, and the prototype handover.
- [[Jana Putrenkow]] — friend; Sven's partner. They look after [[Sam]] on occasion.
- [[Marco Karpowitsch]] — friend; musician, shares the horror-film taste. Birthday 29 Nov.
- [[Milena Zbornik]] — friend of Keven and Fabiola's.
- [[Julia Proest]] — "Jule"; close friend of both, one of Fabiola's wedding witnesses; lawyer,
  Beamtin for Baden-Württemberg.
- [[Myriam Leyser]] — Fabiola's second wedding witness.
- [[Johannes Reus]] — Keven's wedding witness.
- [[Benjamin Ashbrooks]] — guitar in [[Reaching 62 F]].
- [[Rupert Benda]] — keys/synth in [[Reaching 62 F]].
- [[Christian Zander]] — drums in [[Reaching 62 F]].
- [[Max Gunzinam]] — friend; appears in the stadtmobil bookings. Connection unconfirmed.
- [[Linus Biffar]] — friend; Verfahrenstechnik doctorate at the KIT, and Keven's bouldering
  partner of three to four years. Met through [[Johannes Reus]].
- [[Christoph Ziegler]] — Dr. med., Facharzt für Augenheilkunde in Karlsruhe (Mathystraße 35). A
  contact, not an acquaintance; whose doctor he is was never recorded.
- [[Bob Bopp]] — the building's Hausmeister; offered to help mount the cargo-bike Wandanker. First
  name unconfirmed (possibly Oliver), and no way to contact him is recorded anywhere.
- [[Michael Wolber]] — Keven's Engineering Manager at [[Schwarz Digits]], team [[Data & AI II]],
  from 2027-01-04.
- [[Andrej Karpathy]] — AI researcher; originated the [[LLM Wiki]] pattern this vault uses.

## Organizations

- [[Schwarz Digits]] — IT/digital division of the Schwarz Gruppe (Lidl, Kaufland); Keven's
  employer from 2027-01-04, Bad Friedrichshall site, home office five days a week. STACKIT is its
  sovereign-cloud arm.
- [[Data & AI II]] — Keven's team there from 2027-01-04, under [[Michael Wolber]]. What is known,
  what its area publicly sells, the Home Zone in building C, and the week-one questions nothing
  outside the company can answer.
- [[Fit-in Daimlerstrasse]] — the gym he trains at, Daimlerstrasse 1–5 in Karlsruhe. Opening hours,
  and the equipment the training log actually evidences — including the coarse 7/10 kg pin steps
  the whole progression scheme is built around.

## Concepts

- [[decman]] — declarative Arch configuration manager; the tool behind [[Dotfiles]].
- [[Gudrun]] — the household's e-cargo bike, named; lives in the Tiefgarage. The subject of
  [[Cargo bike wall anchor]].
- [[NixOS to Arch migration]] — why Keven left NixOS, what carried over, what was lost.
- [[Home lab decisions]] — why the lab is built as it is, from 73 commits of git history;
  includes the NFS→SMB war story.
- [[Home lab open questions]] — risk register and backlog for the home lab, ranked.
- [[Home lab secret management]] — how nine of the lab's secrets moved to Proton Pass, one per
  release; compare-never-write, and the state-bound-key distinction.
- [[Home lab backup encryption]] — every backup archive encrypted with age, rolled out one archive
  per release with a restore drill at each rung; the single identity is the risk.
- [[LLM Wiki]] — pattern where an LLM maintains a persistent wiki between you and raw sources,
  instead of query-time RAG. The design of this vault.
- [[Memex]] — Vannevar Bush's 1945 associative personal knowledge store; ancestor of the above.
  `confidence: low`, primary source not yet ingested.
- [[Wedding]] — Keven and Fabiola's marriage: civil ceremony Rheinsheim 2022-10-01, celebration
  Hofgut Maisenburg 2023-09-03, and the three witnesses.
- [[Hydration tracking]] — fluid logging and the water-equivalent model; why coffee and tea
  count 1:1 and milk counts more.
- [[Bouldering]] — Keven's pre-gym training history, 3×/week for three to four years, and the
  push/pull asymmetry it explains in the baseline data.

## Projects

- [[Dotfiles]] — declarative Arch config for `kyi-ws` + `kyi-nb`; the lab's control machines.
- [[Home lab]] — **start here for the lab.** Proxmox + 5 Debian VMs, built from Ansible.
- [[Hermes VM]] — the VM this assistant runs on; the lab's only pet.
- [[Media VM]] — Jellyfin/*arr/Immich stack, SMB storage, gluetun VPN.
- [[Deck Lotus]] — the household card collection on the orga VM.
- [[Yuvomi]] — the family planner on the orga VM: tasks, meals, shopping, pantry. **Being retired
  as of 2026-12-29** — the household modules went unused, so the health series it held came back
  to the vault and the household records were discarded. Deployed 2026-12-07; adoption beyond
  Keven himself never happened, which is what settled it.
- [[ntfy]] — the lab's own push server on the orga VM; every alert goes to it.
  Deployed, healthy and delivery-tested to his phone 2026-12-11.
- [[DNS VM]] — unbound; serves *.iwansky.dev from the lab registry.
- [[NetBird VM]] — remote access routing peer.
- [[Ski trip March 2027]] — 4 nights with Jonas and Kaedy, early March 2027. Budget works; the
  Walliserhof-class spa costs 30–120 € pp more than the ceiling. Nothing booked.
- [[Reaching 62 F]] — Keven's band: instrumental post-rock four-piece; he plays bass and bass
  synth. A GbR, active since 2014, three releases, ~40 shows up to 2024 including Das Fest's main
  stage; recording again as of December 2026. Named after the exoplanet Kepler-62f.
- [[Activity duration tracking]] — how long chores, walks and errands actually take, so a day can
  be planned against evidence. The series lives in `data/chores/`; the registry exists because the
  names a job is reported under are not stable keys.
- [[Local wearable data capture]] — getting resting HR, HRV and sleep off a wrist device without a
  vendor cloud. Researched 2026-12-10, nothing bought: his Pixel Watch cannot do it, Garmin plus
  Gadgetbridge can. Holds the selection criteria and why wrist calorie figures stay unused.
- [[Cargo bike wall anchor]] — locking the e-cargo bike in the Tiefgarage; permission granted,
  anchor bought 2026-12-20 and the bike lock already owned, **only the mounting is left**. The
  keyed-alike blocker fell with a product change: the lock-carrying variant scored a lower security
  class, so he took the model without one.
- [[Heating defect]] — the flat's heating, reported to the landlord 2026-12-10 and forwarded by him
  to the Bauträger, with whom Keven now deals directly. Tests run 2026-12-22 found **no signal at
  the actuators**; the levers were opened by hand to check the flow, which leaves those circuits
  unregulated until it is fixed. A reply e-mail is drafted, unsent.
- [[Vault dashboard]] — read-only web view of this vault at `vault.iwansky.dev`: overview,
  health, journal and sessions (the training recaps, since 2026-12-20); Material Design 3,
  password-protected. Relies on the day-file format in `AGENTS.md`.
- [[Path to Lead Engineer]] — Keven's goal at [[Schwarz Digits]]: reaching a Lead Engineer position
  from career level Senior Professional. Holds the interview signal, the unknown promotion
  mechanism, the first-weeks plan and the impact log.

## Areas

- [[About Keven]] — who Keven is and how he wants this system to work. Start here.
- [[Work]] — **starts at [[Schwarz Digits]] 2027-01-04**: Software Engineer, career level Senior
  Professional, team [[Data & AI II]]. Work content may be recorded in the vault as of 2026-12-31.
  Holds the January induction programme and what to bring to day one.
- [[Training plan]] — full-body A/B template, 3x/week; progression, tracking, dashboard
- [[Fitness and health]] — gym, quit-smoking, diet; training log in `data/training/` — quit smoking 2026-11-14, gym 3x/week, vegetarian.
- [[3D printing]] — Bambu Lab H2C; possible prototype work with Sven.
- [[Household]] — the flat, Tiefgarage space, appliances (Roborock S8 Max V Ultra "Rocky"),
  recurring chores.
- [[Email, calendar and tasks]] — Proton Mail (migrated from Gmail, unfinished), the read-only
  calendar feed and why it looks thin, and the task integration that ran through [[Yuvomi]] from
  2026-12-07 until it was retired on 2026-12-29.
- [[Gaming]] — platforms (ten, Sony and Nintendo plus a PC), Retro Games e.V., and the hub for the
  per-game pages. A game gets a page when he plays it; the collection itself is deliberately not
  catalogued.

## Games

One page per game he actually plays: developer, publisher, release date, genre, platform, an
optional 1–10 rating, and a dated play journal in his voice. New section as of 2026-12-22.

- [[Grand Theft Auto VI]] — Rockstar Games, 2026-11-19, action-adventure. Finale finished
  2026-12-21, *"war es definitiv wert"*, still playing. Played on the PlayStation 5, by elimination
  from his platform list.

## Recipes

One page per dish he cooks: the cooking view (quantities as cooked, servings, source URL). The
nutrient arithmetic lives separately in `data/nutrition/foods.json` and neither file restates the
other. Eight pages came out of the household planner on 2026-12-29, when Yuvomi was retired.

- [[Bananen Porridge]] — 1 serving, breakfast. The standing breakfast; logged most days, often
  without the banana.
- [[Couscous-Gemüse-Pfanne mit Kichererbsen]] — 4 servings, Bianca Zapatka, added 2027-01-02 from a
  URL he supplied; not cooked yet. **All components registered 2027-01-02**; no `recipes` key yet
  because several amounts are pieces rather than grams.
- [[Guacamole]] — 2 servings. Registered, so a portion computes.
- [[Hummus]] — **no registry entry, but only Tahin is still missing** since 2027-01-02, when
  Kreuzkümmel was registered alongside the raita's components.
- [[Indisches Butter Chicken]] — 4 servings, vegan despite the name (tofu and coconut milk), after
  Bianca Zapatka. Cooked 2026-12-23 with 350 g of rice instead of 250.
- [[Limetten-Koriander-Reis]] — side dish.
- [[Schnelle Cashew-Gemüse-Pfanne mit Reis]] — 4 servings, Zucker&Jagdwurst, added 2027-01-02 from
  a URL he supplied; not cooked yet. **All components registered 2027-01-02**; no `recipes` key yet
  — the pak choi head weight and the frying oil are unresolved.
- [[Vegane Fajitas mit Gemüse]] — the Like-Chicken version.
- [[Vegane Pasta mit Zitronensoße]] — 2 servings, Zucker&Jagdwurst. **The one recipe that was never
  in the planner**: added 2026-12-29 from the URL he supplied, a day after he cooked it. He runs it
  as a double batch for 4, with spaghetti and Mandelmus, and a vegan steak alongside.
- [[Vegane Raita]] — 4 servings, Bianca Zapatka, added 2027-01-02; the `Minz-Joghurt-Dip` the
  couscous pan serves with. **Blocked on the dairy-free yoghurt alone** since 2027-01-02: it is
  ~3/4 of the dip's energy and needs the actual pack, which no class median can supply.
- [[Vegane Winter-Grain-Bowl mit Ingwer-Kurkuma-Dressing]] — 2 servings.
- [[Veganes Cordon Bleu mit Spätzle in Champignon-Rahmsauce]] — 2 servings, cooked as a double
  batch on 2026-12-15.

## Sources

- [[Ski trip price harvest March 2027]] — priced options for a 4-night ski-and-wellness break,
  2026-12-25; dated bundle quotes incl. lift pass, measured drive times.
  Raw: `raw/clippings/2026-12-25-ski-trip-2027-price-harvest.md`
- [[Resistance training evidence for beginners]] — cited research, 2026-12-04; what the
  volume/frequency/failure literature actually supports for a novice.
- [[Vegetarian nutrition for muscle gain]] — cited research, 2026-12-04; protein targets,
  creatine, German-market sources. Not dietary advice.
- [[Leistungsdiagnostik KIT IfSS 2025]] — treadmill lactate test, KIT/IfSS, 2025-09-09; measured
  LT1/LT2 and the heart-rate zones the cardio prescription now uses.
  Raw: `raw/assets/2025-09-09-leistungsdiagnostik-kit-ifss.pdf`
- [[Grundumsatz measurement KIT 2025]] — indirect calorimetry, KIT, 2025-08-22; basal rate
  1454 kcal/d, 19 % under the predicted norm, but the lab scored its own steady state at 14
  where 40 is the edge of admissible. Raw: `raw/assets/2025-08-22-kit-grundumsatz-measurement.pdf`
- [[Dotfiles repository]] — `kiwansky/dotfiles`, declarative Arch config, read at `80f1b93`.
  Secret scan clean. Raw: `raw/clippings/2026-12-04-dotfiles-repo.md`
- [[Home lab repository]] — `kiwansky/home-lab`, the Ansible source of truth, read at `9557d89`.
  Raw: `raw/clippings/2026-12-04-home-lab-repo.md`
- [[LLM Wiki (Karpathy gist)]] — 2026-04-04 idea file defining the LLM Wiki pattern.
  Raw: `raw/clippings/2026-04-04-karpathy-llm-wiki.md`

## Filed queries

- [[Yuvomi for shared calendar, tasks and meals]] — 2026-12-07; strong for
  tasks and meal/shopping planning, poor for the calendar because Proton has no CalDAV.
  **Acted on: deployed the same day**, see [[Yuvomi]].
- [[Protein target applies every day, not only on training days]] — 2026-12-13; the
  1.6–2.0 g/kg figure is daily by construction of the evidence, cycling it is untested, and the
  MPS time course is contested past 24 h. Confirms the tracker's per-day band needs no change.
- [[Self-hosted YouTube frontends for the home lab]] — 2026-12-18; Invidious plus its mandatory
  companion is the only maintained live frontend and carries an hourly-restart tax; Piped's backend
  is stalled; the archiver class (Pinchflat-NGX, Tube Archivist) fits [[Media VM]] better. Not
  decided yet.
- [[Expected results if the current training continues]] — 2026-12-17; ~2–4 kg of muscle over six
  months if adherence reaches 3×/week. Records the expectation **before** the data, with dated
  checkpoints and falsifiers; adherence (2.0/week) and protein (band floor) dominate, and the
  bodyweight trend is still noise rather than signal.
- [[Is the training programme sound against current evidence]] — 2026-12-30; structure and machines
  check out, four things do not: the plan's own volume figure was **overstated by a third** (it
  assumed each workout runs 2×/week where the rotation gives 1.5), the standing leg curl is the
  wrong machine in the short-hamstring position, weekly cardio is ~40 % of the floor for his
  cardiovascular goal, and the hard session is run on days that confound its own progression rule.
  Carries the full citation ledger and the five non-findings, so neither gets re-searched.