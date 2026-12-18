# read-code

Reading source code is a headache. I do it anyway — because
"starting at" prices and green checks both hide the part that
costs you. I'm allergic to "starting at".

I post what AI agents cost and what they broke, measured in
public:

- **Real bills** — what a run actually charged, not the
  headline rate. If the number came from my own bill or a
  run I paid for, I say so; if it's a vendor's claim, I label
  it that way.
- **Failures** — what broke, what it cost, and the check that
  catches it next time. A failure with no catching check is
  just a story, so I don't stop at the story.
- **Tutorials** — one narrow workflow you can finish from the
  post: exact commands and settings, how to verify it worked,
  and how to roll it back when it doesn't.
- **Measured judgment** — run it or not, trust this claim or
  not, keep this limit or change it. The decision first, the
  evidence right behind it, so you can disagree with the
  numbers in front of you.

The reading is how I get there. I take one repo at a time,
find the one core decision it's built on, and explain it in
plain language with the file and line to prove it. One repo,
one decision, one stealable pattern — then I test whether
the pattern survives contact with a real bill and a real run.

Follow along on X: https://x.com/Lucas_xhub

## Built

- [packet-test](https://github.com/Cchubro/packet-test) — an
  agent hands you a diff and a green check; packet-test runs
  the command in a sandbox, checks whether the diff belongs
  in the project, and seals both into a proof packet a
  reviewer re-runs instead of trusting.

That's it. Read the code, check the bill, steal the decision.
