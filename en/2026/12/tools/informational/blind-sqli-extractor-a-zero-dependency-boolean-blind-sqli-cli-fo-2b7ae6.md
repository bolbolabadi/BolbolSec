# blind-sqli-extractor: A Zero-Dependency Boolean Blind SQLi CLI for PortSwigger Labs

![blind-sqli-extractor: A Zero-Dependency Boolean Blind SQLi CLI for PortSwigger Labs](blind-sqli-extractor-a-zero-dependency-boolean-blind-sqli-cli-fo-2b7ae6.png)

## What the tool is

**blind-sqli-extractor** is a single-script command-line utility (`blind_sqli_extractor.py`) that recovers data through **boolean-based blind SQL injection**, one character at a time, by asking the database a yes/no question and reading the answer out of the HTTP response. The project surfaced as a public listing on the Sploitus aggregator (ID `6F2396E7-8A2E-5540-AE9F-E8BCE70446E2`), where it carries the publication timestamp 2026-12-27 06:29:28.0. The accompanying README is written in Portuguese and describes the tool as a portfolio artifact from an author moving from QA into red teaming, built while working through the free labs of the [PortSwigger Web Security Academy](https://portswigger.net/web-security).

The source does not state a version number, a release tag, or a hosted repository URL for the code, so none can be asserted here. What the README does establish is the license (**MIT**), the dependency footprint (**none beyond Python's standard `urllib`**), and the two lab scenarios the author claims to have solved with the technique.

## Scope: deliberately narrow by construction

This is not a general-purpose injection framework. The README describes an injection point fixed to the `TrackingId` cookie and an extraction loop oriented toward recovering a password-like string. Reusing it against a different parameter or application would require editing the source rather than changing a flag — a design choice that keeps the script small but limits it to the shape of the labs it was written against.

Two oracle strategies are implemented, and they map directly onto two PortSwigger lab titles:

| Oracle mode | Truth condition | Target profile |
| --- | --- | --- |
| `content` | A known string (the README's example is `"Welcome back"`) appears in the response body | Blind SQL injection with conditional responses |
| `error` | A true condition forces an HTTP 500, using Oracle Database's `TO_CHAR(1/0)` division-by-zero construct | Blind SQL injection with conditional errors (Oracle DB) |

Because the only named targets are intentionally vulnerable training environments, the usual notions of affected version, patch level and vendor fix do not apply to this artifact.

## How the extraction loop works

The mechanics are the classic binary side channel. For each position in the target string, the script submits a condition of the form *"is character N equal to X?"* and interprets the result through the configured oracle — either a content differential or a differentiated error state. Iterating across positions and candidate characters reconstructs the full string. The README points readers to a write-up under a `writeups/` folder for the complete reasoning; those write-ups were not part of the material reviewed, so their contents cannot be confirmed.

Two implementation details are worth flagging to anyone evaluating the script:

- **Oracle sanity check.** Before launching the extraction loop, the tool verifies that the oracle actually distinguishes true from false. This prevents hundreds of requests being spent against a non-functioning oracle — a practical guard given that lab instances expire quickly.
- **Zero third-party dependencies.** Only Python's standard `urllib` is used. The README gives no packaging or installation instructions, so running the script depends on invoking the file directly with a Python interpreter, as shown in the usage examples.

## Usage walkthrough

Invocation requires four values per the README: the lab URL, the `TrackingId` cookie value, a valid session cookie, and the oracle mode — plus the expected true-string when `content` mode is selected. The `TrackingId` and `session` values are taken from a clean request to the root of the lab, captured with Burp or the browser developer tools. Replace the uppercase tokens in the examples below with the values from your own authorized training instance.

Content oracle (conditional responses lab):

```bash
python blind_sqli_extractor.py \
  --url LAB_URL \
  --tracking-id TRACKING_ID \
  --session SESSION_COOKIE \
  --oracle content --true-string "Welcome back"
```

Error oracle (conditional errors lab, Oracle DB):

```bash
python blind_sqli_extractor.py \
  --url LAB_URL \
  --tracking-id TRACKING_ID \
  --session SESSION_COOKIE \
  --oracle error
```

The flags are explicit and self-documenting: `--oracle` selects the detection strategy, and `--true-string` supplies the substring that signals a true condition for the content oracle. The error oracle takes no equivalent string, since the signal is the HTTP 500 status itself.

## Advanced features and the roadmap

The README lists three capabilities as **not yet implemented**, and they are the most useful lens on the tool's current ceiling:

- **`time` oracle mode** — a response-delay oracle using `SLEEP`, `pg_sleep` or `WAITFOR DELAY`. Until this ships, targets whose responses are uniform in both body content and status code fall outside the tool's reach.
- **Automatic charset detection** — currently the character set is not derived by the tool, so extraction depends on what the operator supplies or what the script assumes.
- **Binary search per character** — a request-count optimization that would cut the number of round trips compared with a linear character-by-character sweep.

For the two labs the author cites, neither gap is disqualifying: both provide a clean content or error differential. For anything beyond them, the ladder-style extraction and the fixed injection point are the practical constraints.

## How it compares to the alternative the source names

The README positions the script explicitly as a stand-in for **Burp Intruder**, with the stated motivation that the Community edition's throttling is a real cost when a lab instance is about to expire. That is the only comparison the source makes, and it is a fair one on the specific axis of request throughput in a time-boxed environment. The source offers no benchmark, no request-count figures and no side-by-side timing, so the throughput claim should be read as the author's stated rationale rather than a measured result. Other tooling in this space is not discussed in the material reviewed, so no further comparison is asserted here.

## Ethics and legal scope

The README opens with an ethics section restricting the tool to training labs or targets for which explicit authorization exists, and cites Brazil's Lei 12.737 on unauthorized device access, along with the principle that scope is contractual. That framing matters editorially: the tool's functionality is entirely conventional, but its applicability is bounded to environments the operator is permitted to test.

## Verification gaps

Everything above derives from a single aggregator listing and its README text. The repository contents were not examined, the referenced write-ups were not supplied, and no release notes exist in the source. Whether the code behaves exactly as described, whether the advertised labs were in fact solved with it, and whether any variant has been adapted beyond lab targets are all open questions. No vulnerability records are linked to the listing, and no production product is claimed to be affected.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=blind-sqli-extractor-a-zero-dependency-boolean-blind-sqli-cli-fo-2b7ae6)

#blind_sqli_extractor #SQL_injection #PortSwigger #AppSec #RedTeam #DetectionEngineering