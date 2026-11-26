# REQ-3.3 Test: Adjacent headings collapse into one

## Description

Black-box test of the live Markdown preview in REQ-3.3. Vary only the blank line between two headings. The existing publishing case checks the preview text of a bold phrase and a paragraph. Text containment alone cannot detect a missing heading. [Baseline](../baseline/REQ-3.3.spec.ts)

## Requirement: Expected Output

REQ-3.3 requires live Markdown rendering. The specific expectation below follows CommonMark. Verification against the course reference system is pending. Both headings retain their levels. A single newline terminates an ATX heading. [CommonMark §4.2](https://spec.commonmark.org/0.31.2/#atx-headings)

## Test description

Manual browser-based testing using Safari.

1. Open the local site and log in with the seeded account `stack_user@example.com` and password `Password123!`. Click **Ask Question**.
2. Enter the following in **Body** and inspect **Preview**.

   ```markdown
   # Setup

   ## Results
   ```

3. Confirm that the preview contains a level-one heading *Setup* and a level-two heading *Results*. Remove only the empty line and inspect the preview again.

## Observed Output

The bug was reproduced manually in Safari on the local Stack Overflow application.

With a blank line, both headings are displayed separately.
Without a blank line, the preview displays "Setup ## Results" on a single line.

### Evidence

Control input:
![Control](assets/black-box-01-control.png)

Fault-revealing input:
![Bug](assets/black-box-01-bug.png)

Reference system verification is pending.