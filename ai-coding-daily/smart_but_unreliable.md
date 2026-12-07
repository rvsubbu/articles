# Intelligent but Unreliable: How I Reduce the Risk of AI-Assisted Coding

*What I do today, and why*

AI coding models are intelligent and unreliable at the same time. In my last article I tracked four days of AI-assisted work and scored it: [27 right, 12 wrong](https://www.linkedin.com/pulse/27-right-12-wrong-four-days-ai-assisted-coding-work-subramanyan-hr6xc). That is roughly one in three wrong, and what worries me is not the errors I caught. It is the ones I didn’t. I’ve kept counting since then, and the running tally is now 61 right, 46 wrong, or 57% right. That is one engineer’s self-scored count, not a benchmark.

So how do I work with a tool that can dramatically accelerate development while occasionally being confidently wrong? This article is about the process I use to reduce that risk.

This is experience, not an experiment. I haven’t measured whether each practice works, and I will say where I think they fall short. I also arrived at these practices by getting burned, not by reading about them. Others in the industry are saying similar things: in a recent interview, [Satya Nadella](https://www.youtube.com/watch?v=0NE89Nzfk20&t=1s) discussed how hard it is to verify AI-generated code.

None of these ideas are new. Tests first, small PRs, a single source of truth, and independent review are old engineering practice, and I am adapting them, not inventing them. What changed is that writing code is now cheap, so verifying it, and making sure my intent was implemented correctly, is the hard part. These habits matter more than they used to.

## How I got here

I started as a gung-ho AI-assisted coding enthusiast. I was thrilled with its potential. I would begin with a fuzzy idea and let it evolve over many prompts and iterations. Then I got bitten by bugs, hallucinations, and requirements lost in translation. At one point I went back to hand-coding. When I returned to AI-assisted coding, it was reluctantly and with a different approach.

My early prompts were roughly: here is my spec and design, you are the expert implementer, add unit tests, and aim for at least 70-80% coverage. It produced code that looked right. The unit tests passed. But the bugs were still there, because the tests had been written by the same reader who misread my intent. The tests verified the code, not my intent. The problem was sometimes my prompts - I didn’t capture all requirements, I didn’t articulate what I was thinking cleanly. But the end result was often frustrating.

## Six layers, and how closely I read each

The practices that survived are best described by how much attention each one gets. I think of it as a set of microscopes of different magnifying power, from power 1 to power 100.

- **Layer 0, source of truth:** a hand-written design doc, created for every project or fix unless the fix is trivial. *Reading depth: I write it myself, every line familiar.*
- **Layer 1, checks I write:** integration scripts (usually shell scripts) and a first set of unit tests. *Reading depth: I write them myself.*
- **Layer 2, AI-added tests:** extra unit tests, with a coverage floor of around 70-80%. *Reading depth: power 10. I tend to write table-driven tests, and I skim the table rows.*
- **Layer 3, git diff:** logic, tests, and doc artifacts other than the design doc. *Reading depth: power 100 on logic, power 10 on tests, power 1 or 0 on the artifacts.*
- **Layer 4, a second reviewer:** GitHub Copilot’s review of the PR. *Reading depth: not my reading at all.*
- **Layer 5, a human reviewer:** a colleague reviews the PR. *Reading depth: not my reading at all.*

## Layer 0, Spec/Design: Keeping one source of truth

Layer 0 is the design doc. Before any code, I write a source-of-truth design document by hand, as clearly as I can, for every project/fix. I dispense with this only for fixes so simple that a doc would be longer than the fix. I include the role I expect the AI to play, I try to define performance and memory expectations as needed, and I always include a test coverage expectation.

The design evolves as I iterate. AI can spell-check it and give me inputs, but I want every line to be familiar to me. If the design doc and anything else disagree, the design doc wins. I update the doc by hand when it changes. Everything else is checked against it, so it is the one document where I want every line to be mine.

When a project takes more than one person, the design doc is the part we agree on, and for anything moderate in size I get stakeholder sign-off on the first version, before building. That gives everyone a shared reference if the pieces disagree later. Keeping the doc current is on me. After that, each of us is responsible for our own part. I build my own layer 1 checks, so what I deliver is verified against the agreed design however the rest of the project is checked.

For a larger design, I run it through OpenSpec the first time, or the first few times. OpenSpec is a tool that takes the design as the starting point and comes up with questions that expose gaps in my thinking and question my assumptions. It converts the spec into a set of tasks, which can be implemented. I read its output carefully, and refine the design doc using it.

## Layer 1 & 2: Tests

### Layer 1: Core Tests (Integration)

Layer 1 is the one I trust most, because it doesn’t depend on the AI’s reading of my intent. The script is my own translation of my intent, with no AI in between. A shell script that exercises the system from the outside checks behavior against what I expect. Unit tests alone never cover that. On some changes I wrote no unit tests beforehand and relied only on my script.

### Layer 2: Unit Tests

Layer 2 is breadth. I still ask for coverage, and I read the tests, but shallowly. In table-driven tests, each row is an input and the output the AI believes is correct. Skimming the rows is a fast way to compare the AI’s understanding of the requirement with mine. Coverage tells me the code ran, and the assertions tell me what the AI thought it was supposed to do. The caveat is obvious: a weak assertion still counts toward the coverage number, and I only catch what I skim.

## Layer 3, 4, 5: Reviews

### Layer 3: git diff

Layer 3 is where the real reading happens. The diff is the one place my logic review is deep. On one refactoring task the AI lost its way, and the result failed my smell test on a read-through before it reached any other layer. I threw it away and made the change by hand. This is why diff size matters so much.

### Layer 4: Copilot Review

Layer 4 is a second pair of eyes that isn’t mine. I always make GitHub Copilot review the PR. It has often found issues in my code that I missed and the model I used to generate code missed.

I use VSCode as my IDE and, at the time of writing, GPT-Luna 6 is my go-to model to write code as I think that uses the least number of tokens while still producing decent code. GitHub Copilot uses GPT-Sol 6.1 as the model to review the code.

GitHub Copilot’s review isn’t free. Depending on the plan, each review consumes paid credits or quota. My employer covers it, so I don’t see the cost. If that isn’t an option for you, ask a different model in your IDE to review your changes against a baseline commit, whether they are committed or still local. What matters is that the reviewer is independent of the model that wrote the code.

### Layer 5: Colleague Code Reviews

The standard practice of human code reviews is the final gate.

## Why production fixes need small diffs

Before AI, the effort of writing code limited how large a change could get. Now producing a large diff costs the AI nothing, and the cost lands on whoever has to review it. The AI will happily tidy formatting, refactor nearby code, and add things nobody asked for.

For a production fix, usually under time pressure, I can’t afford that. In a firefight the author is often the best-informed reviewer a change will get, and the diff is where I read logic at full power. If it grows too large to read line by line, my strongest check stops working and I’m left trusting the AI and the second reviewer. So I try to keep production fixes small enough that I could explain every line. For instance, I don’t touch whitespace or other cosmetic linter issues in a production fix. If a fix can’t be small, I try to split it into several PRs.

## What still gets through

Bugs still slip through. Of course.

**Design flaws that everyone misses.** A classic example is a notification that fires every time a condition is observed, not once per condition. The code does what the spec says. No test, diff, or review flags it, because nobody wrote the row for “the trigger fires again.” This isn’t an AI problem, since people miss it too, but it shows that no layer of defense catches what nobody thought to ask.

**Inadequate unit tests.** Table-driven tests are the norm for me. When I skim a test table, I can spot a wrong row, but I can’t see a row that isn’t there.

**Drift that looks like freshness.** Once the design has matured, I mostly work by prompt rather than going through OpenSpec for every iteration. The design document remains my source of truth, and the supporting artifacts evolve alongside the changes.

But I don’t systematically verify that every generated artifact remains faithful to the changes in design. A small design change can fan out into a large diff of generated artifacts, and after the first passes I read those at about power 0 to 1. These artifacts are meant as a starting point for anyone using OpenSpec in a later iteration, not as a replacement for the design document. Because they are updated constantly, they look current, and I read them too lightly to tell whether they have drifted. I haven’t solved this.

## What I’d like to try next

I would like to test these practices on public code, where the right answer is known, so that the claims in this article rest on more than my experience. I haven’t done it yet. In the meantime, if you have found a practical way to keep generated specs honest, I’d like to hear it.

Intelligent but unreliable is how I think of these tools, and the layers are how I live with that. They lower the risk without removing it, and I would rather say so than pretend otherwise.

## For skimmers

AI coding models are intelligent and unreliable at the same time, so I don’t trust any single check. I stack layers, from a hand-written design doc and my own integration scripts through to a different model’s review and a human reviewer, and I read each layer at a different depth. The closest reading goes to the git diff, which is why I keep production fixes small enough to explain every line.

None of these practices are new. I’m applying them where writing code is cheap, and verifying it and making sure my intent was implemented correctly is the hard part.

## Related reading

[27 Right, 12 Wrong: Four Days of AI-Assisted Coding Work](https://www.linkedin.com/pulse/27-right-12-wrong-four-days-ai-assisted-coding-work-subramanyan-hr6xc) (LinkedIn). The earlier article this one follows up on. I tracked four days of AI-assisted work and scored each result, which is where the numbers I mention above started. My running tally since then is 61 right and 46 wrong, which is one engineer’s self-scored count, not a benchmark.
