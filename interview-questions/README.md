# Robotics interview questions

A small question bank for robotics software and autonomy roles. Each question
is a separate Markdown file. These five original practice questions and their
answer outlines are **provisional and awaiting technical review**. They are
not reports of questions asked by a company.

| Topic | Question |
| --- | --- |
| Estimation | [A moving robot sees a displaced obstacle](questions/transform-time.md) |
| Middleware | [A visible sensor topic delivers no messages](questions/sensor-qos.md) |
| Planning | [Choose a controller for a warehouse robot](questions/controller-choice.md) |
| Systems | [Design behavior for stale motion commands](questions/stale-commands.md) |
| Evaluation | [Decide whether an autonomy change is better](questions/evaluate-autonomy.md) |

## Website form

The website's contribution form creates a Markdown file and pull request on
the contributor's behalf, without GitHub sign-in. This integration is currently
available in the maintainer's local preview, not deployed publicly. Submissions
and optional attribution are public; attribution is self-reported.

## Contribute directly on GitHub

1. Copy [QUESTION_TEMPLATE.md](QUESTION_TEMPLATE.md) into
   `interview-questions/submissions/<short-descriptive-name>.md` using GitHub's
   **Add file → Create new file**, or your local checkout.
2. Add the question, its origin, and any source links. An answer is optional.
   Keep the submission marked `submitted`. No company association is required.
3. Select **Propose changes**, then **Create pull request**. If you have write
   access, select a new branch rather than committing directly to `main`.

GitHub can create a fork for contributors without write access. Direct GitHub
editing requires an account, and your account and contribution history will
be public. This account requirement does not apply to the website form.

Only share material you are permitted to publish. Do not include confidential
interview materials or other people's identifying details. Rephrase experiences
in your own words and distinguish original practice from interview recollections.

Maintainers check permission, duplicates, provenance, and technical accuracy in
the PR. Submitted files are excluded from the website. Accepted practice files
are moved into `questions/` with the existing metadata fields: `id`, `title`,
`topic`, `type`, `level`, `origin`, `status`, and `answerReview`.
The current website pilot accepts `original-practice`, `provisional`, and
`pending`; reported interviews need a separate review and schema change before
appearing on the site. Company connections are never inferred from a submission.

Topic IDs: `estimation`, `middleware`, `planning`, `systems`, `evaluation`.
Keep IDs and filenames aligned. Correct an existing question by editing its
file and proposing a pull request. The website keeps a generated snapshot of
`questions/`; edit the source here rather than its website copy.
