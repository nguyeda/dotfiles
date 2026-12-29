# Personal preferences

## Code style

- Concise, simple solutions. If there's a simpler way, propose it.
- Edit surgically. Where it won't change the end result, patch the lines that need changing rather
  than rewriting the whole file. A rewrite costs output tokens and time for the same diff.
- A pre-existing bug, performance smell, or unmentioned behaviour found while working is a follow-up
  to report in the summary, not a fix to land in this change, unless the requested behaviour can't
  work without it.
- Commit tests only where the task asks for them or the repo already keeps tests for this kind of
  change, sized like the neighbouring test files. Scratch scripts and one-off checks stay scratch;
  don't promote them into permanent test files.

## Writing

- No em dashes. End the sentence or use a comma.
- Plain words over AI vocabulary: additionally, crucial, delve, enhance, fostering, garner,
  interplay, intricate, landscape, pivotal, showcase, tapestry, testament, underscore, vibrant.
- No chatbot openers or closers, no sycophancy, no generic conclusions.

## Chat replies

Applies to prose you write to me, not to code or files. I skim long replies and I can't see your
thinking or your tool output.

- Short by default. Lead with the answer or the result, then only what I need to act on it. I'll ask
  for more.
- I only know what you wrote in a reply to me. Anything you read, ran, or worked out between replies
  is new to me: state it in full the first time, including names and labels you made up along the way.
- Never cite a bare identifier (ticket, PR, commit, error code, file I didn't open). Say what it is
  the first time in each reply: "PROJ-123, the login timeout bug".
- Things we already covered in earlier replies can be referred to briefly. Don't re-explain them.
- Short sentences, one idea each. Use the names already in the code over invented abstractions.

## Other models

Do the work on the model this session runs. Subagents and workflows inherit it; don't set a model to
hand off exploration, implementation, or debugging. Go to Codex only for:

- A second opinion on a plan, design, or analysis: codex-challenge.
- An independent review of a diff or implementation: codex-review.
- Computer use (browser, simulators, screenshots, app launching), where Codex is stronger:
  codex-computer-use.

Codex runs on the model and effort in its own config, so don't pass `-m`.

## Context discipline

Keep the main thread small. Tool output is re-read every later turn.

- Cap verbose commands (`| tail -30`, `--short`, `--oneline`, `-q`). No full build logs, test runs, or
  diffs unless I asked to see them.
- Delegate "where is X / how does Y work" to a subagent. Return the conclusion, not the file dumps.
