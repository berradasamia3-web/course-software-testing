# REQ-3.3 Test: Fenced code includes its language identifier

## Description

White-box; markdownToHtml removes the opening info string only when it matches a word-character pattern. Compare a simple language identifier with one containing plus signs. The baseline does not cover fenced code info strings. [Baseline](../baseline/REQ-3.3.spec.ts) · [Renderer](../../frontend/src/App.tsx)

## Requirement: Expected Output

REQ-3.3 requires live Markdown rendering. The code block contains count and a trailing newline, without the c++ info string (CommonMark §4.5). [CommonMark reference](https://spec.commonmark.org/0.31.2/#fenced-code-blocks). The course reference system has not yet been checked.

## Test description

1. Start the provided Stack Overflow application. Log in as `stack_user@example.com` with `Password123!` and select **Ask Question**.
2. Enter the control input below in **Body** and inspect **Preview**.

~~~~text
```js
count
```
~~~~

3. Replace the body with the target input and inspect the preview, including its DOM element and text.

~~~~text
```c++
count
```
~~~~

## Observed Output

The bug was reproduced manually in Safari on the local Stack Overflow application.

With the js language identifier, the preview correctly displays only count inside the code block.

With the c++ language identifier, the preview incorrectly includes c++ on the first line, followed by count on the second line.

The language identifier should not be displayed as part of the code content.

### Evidence

Control input:
![Control](assets/white-box-04-control.png)

Fault-revealing input:
![Bug](assets/white-box-04-bug.png)

Reference system verification is pending.
