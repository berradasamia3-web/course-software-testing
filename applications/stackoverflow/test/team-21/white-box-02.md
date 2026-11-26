# REQ-5.5 Test: Deleting an answer comment leaves it visible

## Description

White-box. The public-state builder filters deleted question comments, but passes each answer’s nested comment array to the UI. The baseline deletes a question comment. This test puts the same ownership and deletion operation on an answer. [State builder](../../backend/src/api/state.ts) · [Baseline](../baseline/REQ-5.5.spec.ts)

## Requirement: Expected Output

REQ-5.5 and the shared REQ-5 comment contract require immediate deletion of the author’s comment while preserving the parent post. [Requirements](../../requirements/requirements.yaml)

## Test description

Manual browser-based testing using Safari. Follow the setup instructions in [README](README.md#reproduction).

1. Create a question as `question_creator` and add an answer as `helpful_user`. Use the seeded accounts and data described below.
2. As `comment_delete_user`, add `Remove this comment from the answer.` under the answer. Verify the comment is visible there.
3. Click **Delete** within that comment. Check whether the comment disappears from the answer thread.

For manual setup, append `@example.com` to each account name and use `Password123!`. Use a unique question title of at least 15 characters, the sample question and answer bodies from the [fixture](../baseline/fixtures/data.ts), and the tag `http`.

## Observed Output

The bug was reproduced manually in Safari on the local Stack Overflow application.

Before deletion, the comment "Remove this comment from the answer." is correctly displayed below the answer.

After clicking Delete, the comment remains visible and the application displays the error message "Comment not found".

The expected behavior is to remove the comment immediately while preserving the parent answer and question.

### Evidence

Before deletion:
![Control](assets/white-box-02-control.png)

After deletion:
![Bug](assets/white-box-02-bug.png)

Reference system verification is pending.