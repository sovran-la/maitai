# MAITAI License: brief for counsel

December 21, 2026 · Brandon Sneed

## What we need

Please review MAITAI 1.0, draft 5, and answer the four questions below. The text is
frozen for public comment through January 31, 2027, and then we'll publish 1.0.

- **License text:** [LICENSE at commit 095ff16](https://github.com/sovran-la/maitai/blob/095ff16208cdaf1a388152a34bc5f52bb5a011f2/LICENSE)
- **Plain-English summary and FAQ:** [README at the same commit](https://github.com/sovran-la/maitai/blob/095ff16208cdaf1a388152a34bc5f52bb5a011f2/README.md)
- **Status:** public, marked as a draft, and not yet applied to any software

## What MAITAI is for

MAITAI lets developers say plainly that AI may learn from their code, and that
people may use what it produces. It combines the MIT-0 permission grant with an
explicit AI grant and a patent grant.

Please weigh any proposed change against these goals:

- Maximum permissiveness, with no conditions on users
- Explicit support for AI training, models and output
- No attribution requirement
- No AI disclosure requirement
- Giving back is invited, never required

## Questions

### 1. Recipients of a model or its output (section 2)

Does section 2 give enforceable rights to someone who receives a model or its
output but never had a copy of the Software? Section 1 grants rights to a person
"obtaining a copy," so section 2 extends them to "anyone who receives such a
model or its output." If that isn't enough, what wording would be?

### 2. Patents and model output (section 4)

Does the patent grant follow patented code when part of the Software ends up in
another project, whether a person or an AI put it there? The grant covers "the
Software," and the draft is silent on copied portions and model output.

This is the coverage we intend:

| Scenario | Intended patent coverage |
|---|---|
| Someone uses a MAITAI library in a commercial product | Yes |
| Someone copies one patented function by hand into another project | Yes, if the grant can reach part of the Software |
| An AI reproduces that same function verbatim | Same as copying by hand |
| An AI writes a different implementation of the same patented idea | No |

The last row is a firm limit. Covering it would license a Contributor's patent for
any code, not just the Software. Does section 4 already produce these results? If
not, what wording would?

### 3. Patents acquired later (section 4)

Should the grant expressly cover patents a Contributor acquires after
contributing? "Can license" doesn't say. We lean toward yes, so a Contributor
can't later acquire a patent on their own contribution and assert it against
users.

- [BSD-2-Clause-Patent](https://opensource.org/license/bsdpluspatent), which is
  OSI approved, covers claims "already acquired or hereafter acquired." It also
  tests combinations when the contribution is added, as section 4 does.
- [Apache's CLA FAQ](https://www.apache.org/licenses/cla-faq.html) reads its
  grant the same way: later-acquired claims count, but later combinations don't
  add new ones.

### 4. Irrevocability (sections 1 and 4)

Are the copyright and patent grants irrevocable in practice in the US and EU,
given that no one pays or signs anything? In the US, how should we treat
[17 U.S.C. § 203](https://uscode.house.gov/us/usc/t17/s203/)? It lets authors end
some licenses, including nonexclusive ones, starting 35 years after the grant,
whatever the agreement says. Works made for hire are excluded.

In the EU, how do authors' moral rights affect section 3? In some countries,
including France, the right to be credited is inalienable, so it may survive a
license that doesn't require attribution.

## Deliberate choices

These are intentional. Please flag one only if it creates a legal problem.

- **No patent retaliation clause.** Ending someone's patent license if they sue
  would be a condition on users.
- **No attribution requirement.** The license itself imposes no obligation to
  credit the original author or preserve authorship information.
- **Fair use is preserved.** Granting permission to train is not meant to imply
  that permission was needed.
- **Section 6 is a request.** It says outright that nothing in it is a condition.
- **MIT-0's permission paragraph is unchanged.** Additions sit in separate
  sentences so the familiar text stays recognizable.
