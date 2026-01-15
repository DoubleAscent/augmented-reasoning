# Future Tokens Discovery Phase: Onboarding

## Why

There's a useful analogy between what happened to visual art and what's happening to reasoning. When digital tools arrived, artists who could already draw well discovered that Photoshop and Procreate *multiplied* their existing skill rather than replacing it. The pencil-first crowd found that their fundamentals translated into new media, yielding results they couldn't achieve with either pencil or tablet alone.

We think something similar is available for reasoning. If you already have strong argumentation and rationality skills, LLMs can act as a multiplier. But just as digital art tools can produce garbage in untrained hands, so can LLMs. Consider the parallel to statistical software: a researcher who doesn't understand p-values can p-hack themselves into false confidence, genuinely believing they did good science. The tool amplifies whatever skill (or lack thereof) you bring to it.

Future Tokens is a library of composable reasoning "moves" implemented as Claude Skills. Each move captures a distinct cognitive operation, from generating antitheses to mapping metaphors to excavating hidden assumptions. The broader vision is to explore how these moves can amplify high-quality reasoning for people who already know how to think well.

This discovery phase is step one: we're starting with a single move called **excavate**.

## What

**Excavate** performs assumption archaeology. Given a claim or position, it reveals the layered structure of hidden premises beneath it. The output includes:

- An **assumption tree** with multiple layers of "what must be true for this to make sense?"
- **Cruxes**: the 3-7 load-bearing assumptions where disagreement or uncertainty actually lives
- **Probes**: concrete questions or tests that would update the cruxes

Excavate classifies assumptions into five types: empirical, normative, structural, psychological, and definitional. It flags which assumptions are cruxes, which have high uncertainty, and which offer high leverage for resolving the whole tree.

**The goal of this discovery phase is to produce a trip report.** Over the next few weeks, participants will use excavate on whatever seems relevant in their work. We'll compare notes on what worked, what didn't, and how we modified the skill to suit our contexts. This isn't about finding the "right" way to use excavate. It's about developing shared intuition for where augmented reasoning adds value.

## How

### Setup

The repo is here - https://github.com/jordanrubin/FUTURE_TOKENS

There are two ways to use Future Tokens:

**Option A: Claude Web UI**

1. Clone or download the Future Tokens repository
2. In Claude's web interface, go to Settings > Capabilities > Skills
3. Upload the repository folder and toggle it on

**Option B: Claude Code**

1. In your Claude Code working directory, create a `.claude/skills` folder if it doesn't exist
2. Clone the Future Tokens repository as a subdirectory inside `.claude/skills`

Either approach works. Use whichever fits your workflow.

### Basic Usage

Invoke excavate by name in a conversation:

```
excavate: "Remote work improves productivity"
```

or

```
Can you excavate the assumptions underlying this position? [paste text]
```

This is especially powerful in Claude Code since you can easily pull in lots of context from other files for excavation.

Start with the default skill. If something feels off (too abstract, wrong focus, missing domain context), modify your local copy. Common adjustments include:

- Constraining to specific assumption types (e.g., only empirical and structural, skip psychological)
- Adding domain-specific dimensions to surface (e.g., "always consider timeline assumptions")
- Adjusting verbosity or depth

Track what you change. These modifications are exactly what we want to discuss in the trip report.

### Example

One workflow I've found helpful:
1. Start with a stream-of-consciousness outline for an essay.
2. Run `excavate` on it.
3. Review the surfaced cruxes.
4. Elaborate on the ones that seem important and mention why the irrelevant ones are irrelevant. **This is the most valuable step in this workflow.** It gets the juices flowing to help me think through my essay from different directions.
5. Rinse and repeat.

At the end you have an "over-complete" outline with a lot of context about what your essay is trying to say and why. Then you can start editing to really drive your point home.

But that's just one pattern. The point of this discovery phase is to find your own.

### Join Us

Our next check-in is **February 11 at 3pm EST**. If you'd like to participate in the discovery phase, email varun [at] doubleascent [dot] com.
