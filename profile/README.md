<a href="https://pipebreach.com"><img src="https://pipebreach.com/assets/img/brand/wordmark.png" alt="pipebreach" width="300"></a>

**We break software supply chains before attackers do.**

We study how packages, build pipelines and AI tools get compromised. We publish what we find, with labs you can run yourself.

### Tools

- **[phantom](https://github.com/pipebreach/phantom)** compares a published package with its source code and points out what was added along the way. See it catch four planted cases in [phantom-demo](https://github.com/pipebreach/phantom-demo).

### Labs

| Lab | What you can reproduce | Read |
|---|---|---|
| [slopsquatting-lab](https://github.com/pipebreach/slopsquatting-lab) | How often AI models invent package names, and how predictable those names are | [Post](https://pipebreach.com/posts/slopsquatting-hallucinated-packages/) |
| [hashicorp-ci-breach-lab](https://github.com/pipebreach/hashicorp-ci-breach-lab) | Getting a secret past log masking, and forging a release that passes its checks | [Part 1](https://pipebreach.com/posts/hashicorp-ci-breach-part1/), [Part 2](https://pipebreach.com/posts/hashicorp-ci-breach-part2/) |
| [trivy-action-demo](https://github.com/pipebreach/trivy-action-demo) | A trusted tag that starts running someone else's code | [Post](https://pipebreach.com/posts/pipeline-pointers-not-code/) |

Some of these repositories contain attack code on purpose. Each one says what it does and how to run it safely.

### Contact

Read the research at [pipebreach.com](https://pipebreach.com/research/). Found a mistake in it? [Tell us](https://github.com/pipebreach/feedback-pipebreach). To work with us, write to contact@pipebreach.com. For vulnerabilities, security@pipebreach.com.
