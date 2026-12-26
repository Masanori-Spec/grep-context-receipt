# GrepContextReceipt 1.0

[配布ZIPをダウンロード](./GrepContextReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Python + GNU grep

Review changes to a bounded GNU grep fixed-string query. A migration can preserve the visible text yet change a selected line to surrounding context, change which original row is shown, or merge/split context groups. Declare synthetic file sequences, permitted configuration/pattern choices and observations to protect. The tool selects a minimum repair and verifies the model using actual GNU grep.

No real search roots, recursive traversal, user commands or live log reading are accepted. GNU grep receives only newly created synthetic files, fixed strings, and the supported options.

## Quick walkthrough: same text, different role

The old query matches M with -m1 -A1. Given two consecutive M lines and an x line, the first M is a selected line; the second is context after the cap, even though it also matches the literal. The migration changes to -m2 -A0, selecting both M lines. Visible text is unchanged, but the role/prefix of the second line is different. The example protects the second source-line role and output text.

    python3 grep_context.py plan examples/cap-context-role.json --output-dir repair
    python3 grep_context.py check examples/cap-context-role.json repair/proposal.json --recipe repair/recipe.json

The proposal restores max-count 1 and after-context 1, score [1,1] (one setting site, one fixture trace differing from baseline). The old raw output is f0:1:M and f0-2-M, each LF-terminated. No input file is altered. The plan output directory must be new.

The walkthrough/replay folder contains the recipe, observations and standalone grep_probe.py, plus exported synthetic input files, raw grep-output.txt and exact argv.json under records/<fixture>.

    cd walkthrough/replay
    python3 grep_probe.py recipe.json > actual.json
    cmp actual.json observations.json

This verifies the structured trace against actual grep. To run the exact representative query directly:

    cd records/data
    grep --color=never -F -H -n -B 0 -A 1 -m 1 -e M -- f0

For other fixtures use the trusted exported argv.json. Its array contains the executable and its arguments, not a shell string; preserve boundaries. The standalone probe validates recipes rather than executing arbitrary argv. Replays read the recipe; later edits to exported records are not included. Choose a new redirection filename. Tested Linux with GNU grep 3.11 and CPython 3.12.16 only; requires Python 3.10+ and GNU grep on PATH, no extra Python dependencies, network or paid API.

## Contract

Copy one of 34 examples. Root fields: settings, patterns, fixtures.

- settings has old/current/allow (distinct choices including current). A setting has context (boolean), before/after (0–16), separator ("default" or "none"), max_count (null unlimited, or 0–256), invert (-v), ignore_case (-i) and whole_line (-x), all booleans except counts and separator. context=false requires before=after=0 and separator=none. context=true invokes -B and -A even at zero; separator default uses -- between disjoint groups, none disables markers. A settings object change counts as one site.
- patterns: ordered choice sites, each id, old, current, allow. A value is a fixed ASCII/tab literal (max 128 characters), or null to omit. An empty string is a real pattern. Multiple active patterns select their OR. At least one active pattern is required. Leading hyphens and punctuation are passed safely as arguments to -e; not regex or shell syntax.
- fixtures: id, files (ordered id/rows, synthetic file content as ASCII/tab lines without LF), locks. Empty files and blank lines are allowed. A lock has target old/baseline, mode, file, line. trace observes exit code, raw output and structured records; raw compares exact prefixed LF output with group markers; output compares only visible text lines; origins locks ordered displayed source lines; selected/context lock the ordered source lines of each role; separator_count locks printed group marker count; exit locks grep exit status; origin_role locks one existing source's role ("selected", "context" or "absent"). Provide its file id and positive file-relative line number for origin_role; otherwise set file="" and line=0. Role selected denotes what grep selected, including non-matching text under -v.

Examples: cap-role-free shows why text-only protection misses a role change; cap-per-file verifies max-count is per file; trailing-context-after-cap; zero-context-still-groups shows -A0/-B0 is different from no context options; group-between-files; adjacency-merges-groups; context-origin-same-text; whole-line-versus-contains; and conflicting-role-locks.

## Method and scope

Each file is evaluated independently with fixed-string selection, case policy, exact-line option and inversion. Limit selected rows to the first max_count matches (or non-matches with inversion). Add before/after context clipped to the same file; union overlaps; each row can appear once. Only rows in the capped selection are marked selected. Under -A/-B, distinct non-adjacent groups (including across files) get a separator unless suppressed. Actual GNU grep outputs : for selected and - for context with filename and line prefixes. Native output is checked for exact byte/line identity, then compared with the independent model, including raw group separators and native exit status 0 or 1.

Optimize by edited settings/pattern sites, number of changed whole fixture traces from baseline, then lexicographic choice indexes (settings first). All candidates at the first feasible edit layer must be evaluated. Reference, baseline and selected are confirmed with native grep. check recomputes optimum and can verify recipe. The report contains full input-derived output text and observations; inspect before sharing.

Planner exit 0 match/repair, 2 hold (no feasible choices) or hold_cap (budget exhausted before proof, no proposal), 1 invalid input, model/native disagreement, proposal mismatch or I/O error. Native grep exit 1 means no selected rows, not a probe failure. Bounds: 48 pattern sites plus settings, 1–8 choices each, 24 fixtures, 8 files/fixture, 256 lines/file, 512 lines/fixture, strings up to 256 characters, 512 locks, 20,000 candidate schemas, 180,000 fixture evaluations, 12 million estimated row-pattern work units, 5 MB JSON. C locale, fixed ASCII text, LF-terminated inputs, forced filename/line prefixes. No Unicode folding, regex/word flags, color, arbitrary/custom group separators, recursion, binary/NUL, only-matching extraction, file metadata or live log assumptions.

## Sources and difference

[GNU grep manual](https://www.gnu.org/s/grep/manual/grep.pdf), Context Line Control and General Output Control, specifies overlapping context, role/group separators and trailing context after max-count. [GNU grep live editor](https://grep.js.org/help.html) runs grep on examples. Existing testers such as [grep Context Lines Extractor](https://reytool.com/grep-context-lines-extractor/) generate or test context output. This project instead selects minimum allowed edits across simultaneous old and intended-baseline locks, demonstrating text-vs-role mismatches and producing reproducible source-line/group receipts. Documentation comparison only; no competing product execution, exclusivity or user-demand proof.

## Verification

    python3 tests/oracle.py
    python3 tests/matrix.py
    python3 tests/release.py

Independent complete-assignment oracle uses actual grep output for choice selection rather than the planner model: 214 contracts, 5,488 assignments (5,487 valid, 1,721 feasible), 5,491 native evaluations, 57,215 input rows and 19,860 output records. 48-site case (2^48 nominal choices) proved by 48 candidate evaluations. Dense matrix: 3,840 evaluations, 29,760 input rows, 6,420 selected/2,941 context/853 separator records. Real CLI: 34 examples (26 repair, 6 match, 2 hold); all 32 feasible outputs and standalone replay agree. Direct exported argv replay executed 33 fixture sequences and compared 46 input files. Twenty negative tests and one actual search cap refusal passed. Results under verification/.
