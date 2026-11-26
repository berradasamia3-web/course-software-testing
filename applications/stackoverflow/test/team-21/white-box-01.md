# REQ-3.3 Test: Inline code loses literal asterisks

## Description

White-box test of REQ-3.3. In `renderInline`, the code-span replacement runs first. The bold replacement then scans the entire resulting string, including text inside the generated code element. Select one input that exercises only the first replacement and another that exercises both. The baseline checks a bold phrase outside code. [Renderer](../../frontend/src/App.tsx) · [Baseline](../baseline/REQ-3.3.spec.ts)

## Requirement: Expected Output

REQ-3.3 requires live Markdown rendering. The specific expectation below follows CommonMark. Verification against the course reference system is pending. The code span contains the nine literal characters `**count**`. Code spans preserve emphasis markers. [CommonMark §6.1](https://spec.commonmark.org/0.31.2/#code-spans)

## Test description

Manual browser-based testing using Safari.

1. Open the local site, log in with `stack_user@example.com` and `Password123!`, and click **Ask Question**.
2. Enter the first line below in **Body**. Confirm that **Preview** displays the word `count` as inline code. Replace the entire body with the second line, including both backticks.

   ```text
   `count`
   `**count**`
   ```

## Observed Output

The bug was reproduced manually in Safari on the local Stack Overflow application.

The control input displays count correctly as inline code.

When four asterisks are added inside the code span, the asterisks disappear and the word count is rendered in bold instead of preserving the literal characters.

### Evidence

Control input:
![Control](assets/white-box-01-control.png)

Fault-revealing input:
![Bug](assets/white-box-01-bug.png)

Reference system verification is pending.