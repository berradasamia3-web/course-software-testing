# REQ-3.3 Test: Escaped emphasis markers are interpreted as formatting

## Description

White-box; renderInline applies the emphasis regular expression without handling backslash escapes. Compare unescaped and escaped asterisks. This differs from the baseline bold phrase and the inline-code case: no code span is present. [Baseline](../baseline/REQ-3.3.spec.ts) · [Renderer](../../frontend/src/App.tsx)

## Requirement: Expected Output

REQ-3.3 requires live Markdown rendering. Literal *count* without emphasis or backslashes (CommonMark §2.4). [CommonMark reference](https://spec.commonmark.org/0.31.2/#backslash-escapes). The course reference system has not yet been checked.

## Test description

1. Start the provided Stack Overflow application. Log in as `stack_user@example.com` with `Password123!` and select **Ask Question**.
2. Enter the control input below in **Body** and inspect **Preview**.

~~~~text
*count*
~~~~

3. Replace the body with the target input and inspect the preview, including its DOM element and text.

~~~~text
\*count\*
~~~~

## Observed Output

The bug was reproduced manually in Safari on the local Stack Overflow application.

The control input correctly displays count in italics.

When the asterisks are escaped using backslashes, the preview still renders count in italics. The asterisks disappear and the backslashes remain visible.

The expected behavior is to display the literal text *count* without italic formatting or backslashes.

### Evidence

Control input:
![Control](assets/white-box-03-control.png)

Fault-revealing input:
![Bug](assets/white-box-03-bug.png)

Reference system verification is pending.
