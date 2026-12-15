# Data Dungeon: The Linked Labyrinth

Ancillary resources for Pat Morin’s Open Data Structures in Java.

This project contains editable Word student chapters, a book plan, decorative AI-generated artwork, and chapter-specific Java starter code. Assignments combine code investigation, implementation, testing, and purposeful AI learning practice.

## Start here

Use Java 11 or later with a JDK: both `java -version` and `javac -version` must work. Download this repository and work in one `starter/chapterXX` folder at a time. Compile that folder's Java files with `javac *.java`, then run the main class listed in [SOURCES.md](SOURCES.md). The Word appendix is a reference copy; using the supplied files avoids copy-and-paste errors. Python is needed only for maintainer verification.

Each activity is independent. Starter limitations and defects are intentional; follow the student chapter before repairing them. Reference solutions are public open exemplars, so assessments requiring unseen answers need separate variants.

See [PUBLICATION_REVIEW.md](PUBLICATION_REVIEW.md) for review findings and the remaining human checks.

The earlier publication review is documented in the project history. Its [Java 11/21 verification run](https://github.com/pentaideas/DataDungeon/actions/runs/39815292642) passed all 47 tests on each Java version (nine starter checks and 38 completion checks).

## OER Commons

[One-page publication notices (PDF)](oer-commons/Data_Dungeon_Disclaimers.pdf) · [Editable Word page](oer-commons/Data_Dungeon_Disclaimers.docx) · [Plain text for Open Author](oer-commons/Data_Dungeon_Disclaimers.txt)

The [draft resource description and chapter summaries](oer-commons/Data_Dungeon_OER_Commons.txt) include the full notices. For a layout like [Python Adventure](https://oercommons.org/courseware/lesson/139005/overview), put Grant Information and AI Disclosure in separate sections at the end of the resource. Keep the publication license and source exceptions visible alongside them. The same notices appear on the final page of each activity, instructor guide, and chapter plan.

## Materials

Student documents are in `docs/`. Instructor guides sit beside their reference solutions in `instructor/chapterXX/`; the book plan is in `instructor/`.

- `instructor/Data_Dungeon_Book_Plan.docx`
- `docs/Data_Dungeon_Chapter_1_At_the_Threshold.docx`
- `docs/Data_Dungeon_Chapter_2_The_Adventurers_Pack.docx`
- `docs/Data_Dungeon_Chapter_2_Circular_Queue_Workshop.docx`
- `instructor/chapter01/Data_Dungeon_Chapter_1_Instructor_Guide.docx`
- `instructor/chapter02/Data_Dungeon_Chapter_2_Instructor_Guide.docx`
- `docs/Data_Dungeon_Chapter_3_The_Shifting_Procession.docx`
- `instructor/chapter03/Data_Dungeon_Chapter_3_Instructor_Guide.docx`
- `starter/chapter03/` — independent linked procession workshop
- `instructor/chapter03/` — runnable linked-list reference solution
- `docs/Data_Dungeon_Chapter_4_The_Ordered_Directory.docx`
- `instructor/chapter04/Data_Dungeon_Chapter_4_Instructor_Guide.docx`
- `starter/chapter04/` — optional skiplist search and insertion workshop
- `instructor/chapter04/` — runnable ordered-directory reference solution
- `docs/Data_Dungeon_Chapter_5_The_Keepers_Registry.docx`
- `instructor/chapter05/Data_Dungeon_Chapter_5_Instructor_Guide.docx`
- `starter/chapter05/` — chained artifact registry with lookup, registration, and removal
- `instructor/chapter05/` — runnable solution and small edge-case checker
- `docs/Data_Dungeon_Chapter_6_The_Archive_of_Doors.docx`
- `instructor/chapter06/Data_Dungeon_Chapter_6_Instructor_Guide.docx`
- `starter/chapter06/` — binary search tree lookup, insertion, and insertion-order workshop
- `instructor/chapter06/` — runnable reference solution and diagnosis checker
- `docs/Data_Dungeon_Chapter_10_The_Awakening_Traps.docx`
- `instructor/chapter10/Data_Dungeon_Chapter_10_Instructor_Guide.docx`
- `starter/chapter10/` — binary min-heap event scheduler with traps added during play
- `instructor/chapter10/` — runnable reference solution and compact checker
- `docs/Data_Dungeon_Chapter_11_The_Treasure_Catalogue.docx`
- `instructor/chapter11/Data_Dungeon_Chapter_11_Instructor_Guide.docx`
- `starter/chapter11/` — stable insertion sort and merge sort with comparison experiments
- `instructor/chapter11/` — runnable sorting reference solution
- `docs/Data_Dungeon_Chapter_12_The_Labyrinth_Revealed.docx`
- `instructor/chapter12/Data_Dungeon_Chapter_12_Instructor_Guide.docx`
- `starter/chapter12/` — breadth-first search, shortest routes, and traversal visualization
- `instructor/chapter12/` — runnable BFS reference solution
- `starter/chapter01/` — navigation foundation
- `starter/chapter02/` — inventory activity with deliberate student tasks
- `starter/chapter02_queue/` — independent circular-queue workshop
- `instructor/chapter01/`, `instructor/chapter02/`, `instructor/chapter02_queue/` — complete runnable reference solutions

## Status

The agreed chapter set is complete: Chapters 1–6 and 10–12, plus the Chapter 2 circular-queue workshop. Chapters 7–9 and 13–14 are outside this release; no additional chapters are planned. The book plan records this same complete scope.

Chapter 2 starter code deliberately refuses growth and leaves removal unfinished. All ten activity projects have tested completion paths within their permitted edit scopes. The original starter checks and new completion checks total 47 tests, passing on Java 11 and Java 21. [Verified run](https://github.com/pentaideas/DataDungeon/actions/runs/39815292642). Word layouts have been reviewed. Original contributions are dedicated under CC0 1.0; third-party material retains its applicable terms.

The chapter format follows Michael Penta’s *Companion Materials for OpenStax: Introduction to Python Programming*, Chapter 5 (2025). See the [published resource](https://oercommons.org/courseware/lesson/139005/overview) and [source notes](SOURCES.md#other-credits). Textbook: https://opendatastructures.org/ods-java/

This work was AI-created, human-prompted, human-edited, and human-verified. Text, instructional activities, and code were generated using ChatGPT (OpenAI). Decorative artwork was generated using OpenAI image generation. Classroom review remains appropriate.

## Verification

GitHub Actions checks changes to starter code, solutions, verification files, and Word documents on pushes to main and pull requests. Run the same checks locally with a JDK and Python 3:

```sh
python3 verification/verify_starters.py
python3 verification/verify_completion.py
```

The starter checks preserve the deliberate two-item inventory limit and unfinished removal. Completion checks compile the reference projects, exercise the assigned routes and boundary cases, verify permitted edit scope, and compare the Word starter listings with tested source files, excluding only the exact shared attribution header (the documents carry their own credit). Queue verification includes wrapped growth and 1,000 deterministic mixed operations compared with ArrayDeque. Chapter 3 verification includes 2,000 seeded operations compared with an independent sequence model, reciprocal-link and cursor-identity checks, empty-list reuse, and an exact check that only the two permitted method bodies changed. Chapter 4 checks include 1,000 seeded insertion attempts and queries compared with TreeMap, level membership and shared node identities, exact search-step traces, and permitted edits. Chapter 4 uses explicit heights capped at 3; it does not claim a general logarithmic performance guarantee. Chapter 5 checks include 1,500 seeded operations compared with HashMap, chain membership and survivor identity, negative hash codes, and the three-method edit boundary. The small edge checker is also run against three deliberate defects to confirm that its tests detect head-only lookup, string reference comparison, and destructive bucket removal. The Chapter 5 teaching table has five fixed buckets and does not resize. Chapter 6 checks include 800 seeded operations compared with TreeMap, whole-subtree ordering, node identities, integer boundaries, duplicate rejection, heights from two insertion orders, and the two-method edit boundary. Its diagnosis checker fails on the starter’s reversed branch selection and passes on the repaired solution. Chapter 10 checks include 1,500 seeded operations compared with PriorityQueue, heap order and active-array membership, growth, equal-time ordering, right-child and one-child removals, empty reuse, and the two-method edit boundary. The console adventure verifies follow-up events during play, past-time rejection, and overflow handling. Chapter 11 checks include 300 seeded arrays compared with a stable library sort, preservation of object identities and equal-key order, integer extremes, counter resets, exact comparison experiments, and the two-method edit boundary. Chapter 12 checks include 120 seeded directed graphs compared with an independent all-pairs shortest-path calculation, valid route edges and lengths, empty graphs, cycles, self-loops, duplicate adjacency entries, unreachable rooms, invalid indices, result independence, exact neighbor-order tie-breaking, and the one-method edit boundary. These are maintainer checks, not a general grading suite for arbitrary student solutions.

Instructor solutions are in this public repository and are visible to students. Compile each project folder separately.

## Completion standard for each chapter

Before advancing a chapter, include the student Word assignment, complete starter project, instructor Word guide, runnable reference solution, expected traces, assessment criteria, and teaching notes. Demonstrate each required feature using only permitted changes; test boundary behavior and verify that the Word listings match the Java sources. AI tasks must specify a purpose, permitted assistance, a concrete verification method, and an equivalent access alternative. Student timing and live AI interactions still require classroom observation.

## Grant Information

The contents of these ancillary materials were developed under a grant from the U.S. Department of Education (Department). The Department does not mandate or prescribe practices, models, or other activities described or discussed in this document. The contents of these ancillary materials may contain examples of, adaptations of, and links to resources created and maintained by another public or private organization. The Department does not control or guarantee the accuracy, relevance, timeliness, or completeness of this outside information. The content of these ancillary materials does not necessarily represent the policy of the Department. This publication is not intended to represent the views or policy of, or be an endorsement of any views expressed or materials provided by, any Federal agency.

## Publication license and AI disclosure

Original contributions are dedicated under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You may copy, edit, redistribute, and use them commercially, without an attribution requirement for those contributions. See [LICENSE](LICENSE), [NOTICE.md](NOTICE.md), and [SOURCES.md](SOURCES.md) for scope, source attribution, and chapter-specific changes.

Pat Morin’s *Open Data Structures* and its source code retain [CC BY 2.5 Canada](https://creativecommons.org/licenses/by/2.5/ca/). Their attribution requirement is not waived by this project’s CC0 dedication.

AI tool citation: OpenAI. (2026). *ChatGPT* [large language model]. https://chatgpt.com/. Exact model-version identifiers were not recorded. Human verification does not imply error-free materials or completed classroom trials.

## Adapting these materials

The chapters provide learning activities, implementation constraints, tests, and reflection questions without fixed submission requirements or grading values. Instructor guides retain qualitative criteria for feedback. Instructors may choose their own assessment methods, submission formats, and grading policies; independent learners can use the same activities for self-study.

## Documentation link checks

The **Check documentation links** workflow checks external HTTP(S) URLs in Markdown and Word files on relevant pushes and pull requests, weekly on Mondays, and on manual runs. Word checks include hyperlink relationships and visible URLs in document text, headers, footers, and notes. Run it locally with Python 3:

```sh
python3 verification/check_links.py --report link-report.json
```

HTTP 404/410 responses and unreadable source files fail the check. Authentication/access blocks (including 403), rate limits, and network/server failures are reported separately as warnings requiring review; a successful workflow does not mean these links were verified. The downloadable `documentation-link-report` artifact lists each URL, result, and source files. Redirects are followed, but page anchors, relative/local links, and the accuracy of linked content are not checked. A successful HTTP response may still be a sign-in or challenge page.

