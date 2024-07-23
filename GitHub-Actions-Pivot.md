I'm currently making changes to [`restyled-io/restyler`](https://github.com/restyled-io/restyler) to make it more easily used with [GitHub Actions](https://docs.github.com/en/actions). Once that reaches a suitable point, I'm going to encourage all users to migrate to this approach instead of jobs that get run on Restyled infrastructure. Eventually, I plan to decommission that infrastructure and support only GitHub Actions usage. Restyled will no longer be a source-available business with a free offering and paid features; it will just be an open source project. As such, I will likely re-license it AGPL, stop with the CLA, etc.

## Why

I started Restyled in August of 2017 because I wanted a thing like it to exist. In the past 6 years, I've managed to build an extremely robust and automated architecture that I'm very proud of. This robustness and automation has allowed me to spend time on it when I wanted, but _only_ when I wanted. I'd go months or years without committing anything, then spend a weekend rewriting some huge component to experiment with a new technology. Despite having 72,000+ repositories, with 5,000+ unique owners, running 1,000+ Restyled jobs every day, I still managed to keep the all-in costs to me under $100 per month, and I can count on one hand the number of times I've had to respond to any kind of outage during those 6 years. All the while, I (and [others](https://github.com/restyled-io/restylers/graphs/contributors)) maintained about [60 individual Restylers](https://docs.restyled.io/available-restylers/) through a robust CI/CD process. Paid Restyled usage comes to $60 a month, so I was happy to pay that $40 a month difference for this "hobby" that also provides a service to that many users.

During that time, GitHub Actions was created and has grown massively. It's clear that if I were to do it over, that's what I would've done. In fact, taking our `restyler` CLI and calling it from a workflow alongside `actions/checkout` and `peter-evans/create-pull-request` actually works today, with no changes, and the resulting user experience mirrors that of our hosted offering perfectly for many (but not all) use-cases.

So, with yet another email from Heroku about how my Redis add-on is end-of-life and I have to update, and seeing just how feasible it is to use GitHub Actions to provide the exact same service to users, I've decided to pursue this pivot.

## When

You are able to [convert your projects](https://github.com/restyled-io/restyled.io/wiki/GitHub-Actions) away from hosted restyling and to a GitHub actions workflow right now. How well this works will depend on your specific use-case and change over time as I continue to iterate. I plan to leave things in this state for at least 3 months collecting feedback, particularly from paid users.

| Date | Action | Status |
| --- | --- | -- |
| 2024-07-23 | GHA usage available | :heavy_check_mark: |
| TBD | Paid plans no longer available from GitHub marketplace | |
| TBD | All paid users have migrated to GHA | |
| TBD > 3 months | Hosted usage emits an error status to PRs | |
| TBD | Hosted usage will stop accepting webhooks | |
| TBD | App removed from GitHub | |

## How will this affect me?

If you are a user of Restyled for PRs that are "same origin" (so not from forks). You will need to add a [small GitHub workflow](https://github.com/restyled-io/restyled.io/wiki/GitHub-Actions#examples) that runs Restyled. Your PRs will then trigger this workflow, which will do all the same things Restyled used to. The process of receiving style fixes via a sibling PR that can be merged directly into yours will not change. I encourage users in this group to make the switch as soon as possible.

If you are a user of Restyled for PRs that are forks, you're experience may change. Forks are difficult for Restyled to handle generally, and we've landed on a workflow whereby Restyled makes changes and stores a patch file that can be applied by your contributor. Doing things through GitHub Actions doesn't give us the best options for storing the patch file. I hope to explore this problem during the "beta" period. Users in this group can hold off, or dive in and help decide our future.

If you do nothing, you _may_ find that the hosted offering changes slightly. I will not change or remove _functionality_, but it's possible that the "view Job" experience might degrade. This is because I plan to re-architect things such that a hosted run actually invokes the GitHub Actions process (using [act](https://github.com/nektos/act)), which may introduce constraints on the actual logged output.

To my many users and contributors, thank you! Any questions, please [email](mailto:support@restyled.io).