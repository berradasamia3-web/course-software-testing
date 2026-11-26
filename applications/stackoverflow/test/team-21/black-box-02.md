# REQ-3.3 Test: Level-four heading is displayed as plain text

## Description

Black-box; vary only the number of leading hash marks from three to four. The baseline exercises bold text, not heading levels. [Baseline](../baseline/REQ-3.3.spec.ts) · [Renderer](../../frontend/src/App.tsx)

## Requirement: Expected Output

REQ-3.3 requires live Markdown rendering. A level-four heading with text Setup (CommonMark §4.2). [CommonMark reference](https://spec.commonmark.org/0.31.2/#atx-headings). The course reference system has not yet been checked.

## Test description

1. Start the provided Stack Overflow application. Log in as `stack_user@example.com` with `Password123!` and select **Ask Question**.
2. Enter the control input below in **Body** and inspect **Preview**.

~~~~text
### Setup
~~~~

3. Replace the body with the target input and inspect the preview, including its DOM element and text.

~~~~text
#### Setup
~~~~

## Observed Output

The bug was reproduced manually in Safari on the local Stack Overflow application.

With three hash marks (### Setup), the preview correctly displays Setup without the Markdown markers.

With four hash marks (#### Setup), the preview displays the literal text "#### Setup" instead of rendering a level-four heading.

### Evidence

Control input:
![Control](assets/black-box-02-control.png)

Fault-revealing input:
![Bug](assets/black-box-02-bug.png)

Reference system verification is pending.
