# muse-bounty-gate-checks

A [Muse](https://muse.ai) skill that teaches your agent to verify a
bounty, contest, or money-making lead **before** recommending it — or
declaring it impossible.

![Example gate check: every gate verified against its source, ending in a verdict](assets/example-gate-check.png)

Bounty posts are marketing. This skill makes the agent check, in order:

1. **Delivery route** — what the rules actually require you to submit
   (public repo? source bundle? recording?), quoted from the rules text,
   not assumed from the post.
2. **Eligibility gates** — residence-country lists in both the sign-up
   flow and the terms, real-name/KYC, same-name bank card or phone,
   account age, invite codes.
3. **Fees and paid tools** — entry fee, required subscriptions, and
   whether the "free" route is really free in the account that will use
   it, checked live.
4. **Payout and deadline** — how winners are paid, withdrawal thresholds,
   whether the payout rail works in your country, and the deadline
   re-pulled live and converted properly.
5. **A gate table with sources** — every gate marked checked/unchecked
   with the source it was read from, and a verdict (worth doing / watch /
   skip) before any how-to.

It exists because the expensive failures are boring ones: building for a
contest whose rules required a different delivery route, or discovering
after hours of work that your country was never on the eligibility list.

## Install

One line, via the [skills CLI](https://skills.sh):

```sh
npx skills add SuCicada/muse-bounty-gate-checks
```

Or clone this repository into your Muse custom-skills directory:

```sh
git clone https://github.com/SuCicada/muse-bounty-gate-checks \
  ~/workspace/custom-skills/bounty_gate_checks
```

Adjust the target path to wherever your Muse setup loads custom skills
from. The skill is a single `SKILL.md`; there is nothing to build.

## Example prompts

- "Here's a bounty post I saw — is it worth doing?" *(paste the link)*
- "Check whether I can enter this contest from my country, and what it
  would cost."
- "Verify the delivery route and entry fee from the rules before we
  start building."

## Worked example — when a repo link won't count

Fictional contest. The promo says “Build a puzzle and share your GitHub
link.” You plan to submit the repo after the build. Then you read the
submission rules.

> Upload a source ZIP and one continuous screen recording through the
> entry form. Start recording before you write the first line of code.
> Repository links and recordings of a finished demo do not qualify.

You already built the puzzle without recording. You can still zip the
source, but a walkthrough won't cover the build. A fresh entry would
need a new puzzle and a recording from the start.

| Gate | Status | Source |
|---|---|---|
| Delivery route | ✅ Form accepts a source ZIP and recording | Rules, “Submission” |
| Build recording | ❌ Missing from the first line of code | Recording requirements above and your build notes |
| Time to restart | ❌ 20 minutes left for a two-hour build | Entry form countdown and your build notes |

**Skip.** The required build recording is missing and there's no time
to start over.

## 中文说明

这是一个 Muse skill：当你把赏金、竞赛或赚钱线索帖子发给 Muse 并问
「能做吗」时，它会先按顺序核查——交付方式（规则原文怎么说）、资格门
（地区/实名/同名银行卡/邀请码）、费用与付费工具（免费路线是否真免费，
现场核）、打款方式与截止时间——最后给一张带来源的门核查表和结论
（可做 / 观望 / 跳过），而不是直接开干或直接判死刑。

安装：一行命令 `npx skills add SuCicada/muse-bounty-gate-checks`，
或把本仓库 clone 到你的 Muse custom-skills 目录。单个 `SKILL.md`，
无需构建。

## License

MIT © SuCicada
