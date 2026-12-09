---
title: The Muddy Water Problem
description: Simple problem marred by secondary complexities
tags: []
category: Thinking
created_at: 2026-12-08 22:33:57
updated_at: 2026-12-08 22:33:57
---

It seems like in pure fields such as math and coding competitions,
every problem is very isolated and idealized,
so solving the problem mostly means:

1. Understanding the scope of the problem
2. Abstracting the problem and connecting it to known frameworks and algorithms
3. Implementing the algorithm

In the real world, whether you're dealing with engineering problems or people problems,
holy,
problems are neither isolated nor idealized anymore.
A smaller problem may sit within an existing behemoth of a system marred by other problems.
And the action you take may have side effects that sway other stuff, which can create opposition
and degenerate into a muddy water.

Here are two examples, one from engineering and the other from dealing with people:

Suppose I'm an ads system like ChatGPT ads.
And suppose I want to have a feature that enables [rollover of unused ad budgets](https://help.openai.com/en/articles/20001413-daily-budgets-and-spending-limits-for-chatgpt-ads), which was my summer internship project.
This way, advertisers can spend their unused money, and OpenAI can capture a bit more revenue.

Conceptually, it's just rolling over unused budget, as straightforward as that is.
But implementing this solution requires:

1. Thinking about and handling edge cases. What if the campaign ends in the middle of the week? What if the campaign budget changes? What if the week gains or loses an hour because of daylight saving time? What if the campaign duration changes?
2. Adjusting upstream and downstream finance and billing pipelines to get the information needed to determine what's "unused" without breaking the existing Kafka message schemas.
3. Planning for what happens when the rollover calculation service fails. I thought this would never happen in production, and oh boy, was this intern wrong. Perfectly coded algorithms can fail because the underlying infrastructure can fail once or twice a year.

**The core problem is super straightforward. The secondary considerations carry most of the weight.**

And now an example of a people problem from back in high school,
where I served as Clubs Commissioner and handled new club applications:

1. Someone applied to start a new club a month after that year's new club application cycle ended.
2. Usually, it's an obvious hard NO. "Just apply again next year."
3. But they were applying to start a cultural club, like a "Chinese student culture club." Not exactly that, but you know, just an example.
4. The previous year, when we turned down a cultural club because it applied late, the applicant got extremely upset and fought hard with the student government over it. They argued that denying their club was a sign that the student government didn't care about their cultural identity.
5. OK, so do we approve this one or deny it?
6. If we do approve it, we confirm a dangerous precedent and send the message that anyone can start a cultural club at any time and get approved automatically.
7. But that's extremely unfair to the rest of the clubs. Getting a new club approved is a rare opportunity at Cupertino High School, given that we already have 80 clubs on campus. Applicants would meticulously draft their application materials and survive a few rounds of interviews in the hope of getting in. And now we just automatically approve any club in this category?
8. And does that mean I can start a "Beijing Students Club" and a "Shanghai Students Club," break things down into ever more specific cultural groups, and start hundreds of clubs that all get approved automatically?
9. But do we want to risk another culture war by turning down a new club application because the applicant was late?

The rule is clear. Turn down clubs that submit their applications late. In this case, the application arrived more than a month after the application cycle ended, and the new clubs had already been announced.
But the conflicting side effects are:

1. Risking another controversy if the applicants decide to wage a war over it
2. Being deeply unfair to other new club applicants

**The decision at the core of the problem is simple. The complexity comes from the danger of the conflicting side effects.**
In this case, the decision became more about minimizing side effects than solving the core problem.

Muddy water.
