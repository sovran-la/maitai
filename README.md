# MAITAI

[![License: MAITAI](https://img.shields.io/badge/license-MAITAI-ff7a59)](LICENSE)

**Free for humans. Free for machines.**

**M**ay **AI** **T**rain **A**nd **I**terate.

## We want our code to teach

Every developer learned from someone else's code. We want the next generation to
have the same chance, and the models they build, too.

MAITAI is a permissive software license for people who want AI to learn from
their code, and want everyone to benefit from what comes out of it.

It starts from [MIT-0](https://opensource.org/license/mit-0), the version of the
MIT license with no attribution requirement, and says out loud what older
licenses leave open.

Take it. Train on it. Pass it on.

> **1.0 is open for public comment through January 31, 2027.** Draft 5 is the
> text under review. [Open an issue](https://github.com/sovran-la/maitai/issues)
> to challenge it. We'll answer every one, make the changes that hold up, and
> then publish 1.0.

## Why

The licenses most of us use were written before anyone trained a model on source
code. MIT lets you do nearly anything, as long as its notice goes along with
"copies or substantial portions" of the software. What does that mean for a
model's weights, or for the code it writes? There's no settled answer.

Some projects have responded by locking AI out or adding disclosure rules. That's
their call. MAITAI is for those of us who want to go the other way.

## What it says

| Section | In plain English |
|---|---|
| 1. Permission | Do what you want with the software, including sell it. The license grants this irrevocably. |
| 2. AI Use | That includes training on it, and using or selling the models and their output. It covers people who receive a model or its output, too. It doesn't take away any rights the law already gives you, like fair use. |
| 3. No Attribution or Disclosure | You don't owe credit, a notice, or an explanation of whether AI was involved. |
| 4. Patents | Contributors license you any patents they control that their contributions need. |
| 5. No Warranty | It comes as is. If it breaks, that's on you. |
| 6. Pass It On | A request, not a rule. |

This table is only a summary. The [LICENSE](LICENSE) is what counts.

## Questions

**Can someone take my code and pass it off as their own?**
This license won't stop them. That's the cost of asking for nothing in return. If
that bothers you, use a license that requires attribution.

**Can a company train a proprietary model on my code, charge for it, and give nothing back?**
Yes, and that's on purpose. We'd love for them to share something back, but
that's their call.

**Does this mean AI training needs permission?**
No. The license takes no position on that. It gives permission so nobody has to
wonder, and says plainly that it doesn't imply permission was needed.

**What if the code is on a site that blocks AI crawlers?**
You still have the rights to the code. The license doesn't give you access to
anyone's website or service, so the site's own rules still apply there.

**Does it stop a project from requiring AI disclosure?**
No. The license doesn't require disclosure, but projects can still set their own
contribution rules.

**If I open a pull request and it's rejected, have I licensed my patents?**
No. The patent grant only covers work that's accepted into the project.

**Why keep the license file if I don't have to?**
It's the easiest way to show the people you share the code with that they have
these rights, including the patent grant.

**Can I put it on any code I have?**
Only on code you have the right to license. Code from other contributors,
vendored code, or work your employer owns needs their permission. The grant is
irrevocable, so be sure before you release something under it.

**Can I change the license?**
Copy the text freely. If you change the terms, change the name too, so MAITAI
always means the same thing.

**Has a lawyer reviewed it?**
Not formally. It builds on language from MIT-0 and Apache 2.0, and the questions
we think deserve a legal opinion are [public](COUNSEL-BRIEF.md). If you have one,
open an issue.

**Is it OSI approved?**
No. License scanners won't recognize it either.

## Using it

Once 1.0 is final:

1. Copy [LICENSE](LICENSE) into your project and fill in the year and copyright
   holder.
2. Set your license identifier. MAITAI isn't on the SPDX list, so it needs a
   `LicenseRef`:

   ```text
   SPDX-License-Identifier: LicenseRef-MAITAI-1.0
   ```

If your users need a license their tools already know, offer two and let them
choose. Include the full text of both licenses in your project.

MIT is the most widely recognized:

```text
SPDX-License-Identifier: MIT OR LicenseRef-MAITAI-1.0
```

MIT-0 requires no attribution, so that holds whichever license they pick:

```text
SPDX-License-Identifier: MIT-0 OR LicenseRef-MAITAI-1.0
```

Offering a second license also helps with tools that collect training data,
since they may skip code with a license they don't recognize.

## Feedback

[Open an issue](https://github.com/sovran-la/maitai/issues), or join one of the
open questions there. Tell us where it breaks.

Nothing here is legal advice.
