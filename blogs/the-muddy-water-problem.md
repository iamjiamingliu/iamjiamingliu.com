---
title: The Muddy Water Problem
description: Simple problem marred by secondary complexities
tags: []
category: Thinking
created_at: 2026-12-08 22:33:57
updated_at: 2026-12-08 22:33:57
---

Seems like in pure fields such as math and coding competitions,
every problem is very isolated and idealized,
so that solving the problem mostly means:

1. Understanding the problem scope
2. Abstract and connect the problem to some known frameworks and algorithms
3. Implement the algorithm

In real world, whether it's engineering problems or people problems,
holy,
problems are neither isolated nor idealized anymore.
A smaller problem may sit in the larger realm of the existing behemoth system marred with other problems.
And, the action executed may create side effects that sway other stuff, which can create opposition or more challenges.

Here's two examples, one from engineering, the other from people:

Suppose I am an ads system like ChatGPT ads.
And one day, I want to enable [rollover of unused ad budgets](https://help.openai.com/en/articles/20001413-daily-budgets-and-spending-limits-for-chatgpt-ads), which was my summer internship project.
Conceptually, it's just rolling over unused budget, as straight-forward as that is.
But implemention wide, carrying out this sollution requires:

1. Thinking about and handling edge cases. What if the campaign ends in the middle of the week? What if the campaign budget changes? What if there's a leap hour in the week from daytime savings? What if the campaign duration changes?
2. Adjusting upstream and downstream finance billing pipelines to get the relevant information needed to determine what's "unused" and how to not break the existing Kafka message schemas.
3. What happens when the rollover calculation service fails? I thought this would never in production, and oh boy was an intern so wrong about this. Perfectly coded algorithm fail because the underlying infrastructure can fail once or twice a year.

To make this feature happen is like adding a new lane on a bridge.
You need think about, discuss, concur, and carry out changes throughout the upstream and downstream,
not break existing things,
and still be resilient when other people break your thing.

**The core problem is super straight-forward. The secondary considerations are the bulk of weight.**

And now an example of a people problem from back in high school,
where I was serving as Clubs Commissioner handling new club applications:

1. Someone applied to start a new club a month after that year's new club admission cycle ended
2. Usually, it's an obvious hard NO, "just apply again next year"
3. But they are culture club, so like, "Chinese student culture club" for example. Not exactly that, but, just an example
4. And in the previous year when we turned down a culture club because it applied late, the applicant got extremely upset and fought a hard war with the student government about it, arguing that denying their club is a sign that the student government doesn't care about a cultural identity.
5. Ok, so do we approve this one or deny it?
6. If we do approve it, we set a dangerous example and message that, anyone is welcome to start a cultural club anytime and get auto approved.
7. But that's extremely unfair to the rest of the clubs. Being approved for a new club is a rare opportunity at Cupertino High School given we already have 80 clubs on campus. Applicants would meticulously draft their application material, survive a few rounds of interviews, with a hope of getting in. And now we just let any club of a category auto approve?
8. And, does it mean if I go start a "Beijing students club" and "Shanghai student club" and break it down by as granular as a culture as possible, and I start hundreds of them, also auto approved?
9. But do we want to risk another culture war by turning down a new club application because they are late?

The rule is clear: turn away clubs who submitted application late, in this case, more than a month after the application cycle finished and new clubs chosen got announced already.
But the conflicting side effects are:
1. Risking another controversy, if the applicants decide to wage a war on that
2. Create a huge unfairness of new club applicants

**The core problem decision is simple. The complexity is the conflicting side effects of terrible magnitudes.**
In this case, the decision became about minimizing side effects more than the objective core problem.
