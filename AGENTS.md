# Working on Folio

Read [WORLD.md](WORLD.md) and [Compositions](docs/compositions.md). Apply `gazette-theme-base`’s `AGENTS.md` for shared behavior, ownership, neutral fixtures and verification. Pale’s [design guidance](https://github.com/getHarshOnline/pale/blob/main/packages/design/INDEX.md) gives the design method, and its [browser task](https://github.com/getHarshOnline/pale/blob/main/packages/design/browser-task.md) page gives the browser review route.

This repository owns Folio’s presentation. `design-tokens` owns values and the workspace supplies identity, content, selected sources and destinations. Follow the [build and check route](README.md#build-and-check); edit values at the producer, not in generated captures.

Preserve the opening film through the aperture and its focal registration above the divider. Foreground film is an optional source form, not the current Home selection. Keep parallel cases equal and assign copy roles explicitly. Programme accounts use Sequence and ordinary projects use Product; Paper remains a future selector for actual papers.

Check recognition without accent and held light in both modes. Fixtures use fictional content; presentation preserves facts, units, sources, status and destinations. Report engine gaps to Base or Gazette’s owner while retaining the approved treatment. Implementation and checks do not constitute approval. Work in this repository; the workspace chooses what renders.

## Shared design review

Read Pale’s [Recognize unconsidered design choices](https://github.com/getHarshOnline/pale/blob/main/packages/design/art-direction/recognize-defaults.md). Use its concrete tells, whole-treatment diagnoses and earned exceptions to review the actual composition. A familiar technique needs a reason from the subject; the catalogue does not ban it merely for being familiar.

## Shared repository rules

<!-- BEGIN shared repository rules -->

- Review a source file above 1,000 lines and split it by concern before 1,500.
- Keep Rust tests under `tests/`; keep Go's `_test.go` files beside their package.
- Finish a goal with the codebase the same size or smaller unless a requested feature requires growth. Preserve the behaviour, tests, cases and examples.
- Every engine must build from a fresh clone on Linux and macOS.
- Keep generated API reference and build output out of Git; change their source or generator.
- Write comments and API documentation for the code's reader. A crate or module comment first says what it is for in the system, what it builds on and what builds on it, then its purpose, inputs, results and useful edge cases, with the purpose written problem-first in the present tense: the problem it solves and what solves it today. One plain line after that opening says what is not built yet, as the problem now in front of it, and a negative appears only where a reader would expect the opposite: a limit stated as a property of what exists stays ("it runs on loopback with no caller authentication"), while a negative measured against the finished design is a hedge. Keep them self-contained, with links inside the repository.
- Push each repository as one commit whose whole message is `init`, with Harsh as author and committer under the account the folder uses and no `Co-Authored-By` or `Claude-Session` trailers; later commits stay short and plain.
- Describe the present design and research. The repository neither links nor ships lineage: earlier papers, predecessor versions, history tags and the commits behind them.
- Public repository files, including generated text, link within the repository or to public addresses their readers can open.
- A README is the repository's front door: it carries the product account for the technical reader who arrives there, opening with the product's plain name and the problem it solves, in the words its published pages use.
- Name every operation, command, tool, type, field and variable so a reader without its author's context can tell what it does, what it enables and when to use it; docstrings say the same. Keep full-field record schemas for the engine's consistency, named in plain words like everything else, and author each surface's schemas separately, one per intent, in its caller's terms: SDKs and APIs, the command line, the language server and the agent protocols (MCP, A2A, ACP) are different surfaces with different callers, and the agent protocols compose intents over the operations the others expose.
- Write each Markdown paragraph on one source line. Run the repository's formatter with `proseWrap: never` on changed Markdown.

<!-- END shared repository rules -->
