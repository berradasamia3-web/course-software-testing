# Stack Overflow — Fault-revealing tests

## Team 21

### Team members

- SAMIA BERRADA — 724370990055
- Léon Zhu — 724370990053
- Pierre 
## Test cases

| Test | Method | Requirement | Local result |
|---|---|---|---|
| [Adjacent headings](black-box-01.md) | Black-box | REQ-3.3 | Failure reproduced |
| [Level-four heading](black-box-02.md) | Black-box | REQ-3.3 | Failure reproduced |
| [Inline code](white-box-01.md) | White-box | REQ-3.3 | Failure reproduced |
| [Answer comment deletion](white-box-02.md) | White-box | REQ-5.5 | Failure reproduced |
| [Escaped emphasis](white-box-03.md) | White-box | REQ-3.3 | Failure reproduced |
| [Fenced code language identifier](white-box-04.md) | White-box | REQ-3.3 | Failure reproduced |

## Testing environment

- Operating system: macOS
- Browser: Safari
- Application: Stack Overflow
- Testing method: Manual testing
- Local URL: http://localhost:3000

## Reproduction

From the Stack Overflow application directory:

1. Run `npm ci --include=dev --include=optional`.
2. Run `sh start.sh`.
3. Open the URL printed by the launcher.
4. Follow the reproduction steps in each test document.
5. Compare the expected and observed outputs.

## Evidence

All six tests were reproduced manually.

The assets directory contains 12 screenshots showing
the control inputs and fault-revealing results.

## Expected behavior and limitations

The expected outputs are based on the requirements
and, for Markdown rendering, the CommonMark specification.

REQ-5.5 explicitly requires immediate deletion of
a user's own comment.

The reference directory contains static screenshots.
An independent executable reference comparison
has not been performed.

The application requirements do not explicitly specify
full CommonMark compliance.

## Conclusion

Six fault-revealing cases were reproduced locally:
two black-box tests and four white-box tests.

The observed failures concern Markdown rendering
and answer comment deletion.

The application source code and baseline tests
were not modified.