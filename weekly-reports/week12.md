# CKB Builder Track Weekly Report - Week 12

**Name:** Ebube Ugwu  
**Week Ending:** 26-07-2026

## _Week 12: End of the builder track, start of the capstone search_

This week felt different from the previous ones.

According to the CKB Builder Handbook, reaching week 12 marks the end of the main builder programme track, so my attention shifted from "what should I study next?" to "what should I build as my capstone?"

Because the previous weeks were heavily affected by the Fiber hackathon, I used this week mainly to clarify expectations for the end of the track, choose a direction for a serious capstone project, and get feedback before committing too early to the wrong idea.

So while this week was lighter on implementation, it was still important progress. I spent it validating whether my next project idea actually makes sense on CKB.

---

## Clarifying What Comes After Week 12

My first step this week was to confirm what week 12 actually means in practice.

I checked with Neon to understand whether reporting ends here or whether future reports continue beyond the original 12-week builder track.

That mattered because it changes how ambitious the capstone can be:

- If week 12 was a hard stop, then I would likely need to finish with something smaller and faster.
- If the programme could continue, then I could take more time to explore a stronger idea with real long-term potential.

After that discussion, Neon confirmed two useful things:

- my programme would be extended into **August 2026**
- my future reports could focus on **project development progress** rather than only study progress

That gave me breathing room to think beyond a rushed MVP and aim for something that could potentially become a more serious production-oriented project later.

---

## Capstone Direction I Pitched

The first capstone concept I pitched was a **rotating savings / credit union style dApp** on CKB.

Locally, the concept is very familiar. It is the kind of group savings structure where multiple people contribute on a schedule, and members receive the pooled amount in turns.

What made the idea attractive to me was the possibility of combining:

- the accountability of group saving
- early access to pooled capital for participants
- scriptable fund rules on-chain
- a more transparent alternative to relying entirely on one trusted organizer

My early thought was that a system like this might become more interesting on-chain if paired with **iCKB**, especially if the savings side could benefit from a yield-preserving or DAO-related angle instead of just recreating an offline community practice with extra blockchain friction.

At that stage, I felt the idea had enough cultural familiarity and enough financial logic to be worth exploring further.

![Sou-Sou reference](../images/week-12/Sou-Sou-video.png)

![Ronda reference](../images/week-12/Ronda.png)

---

## Neon&apos;s Feedback and the iCKB Angle

After hearing the basic idea, Neon recommended that I look into **iCKB** more closely.

That was useful because it pushed the idea beyond a plain savings dApp and toward a direction that is more native to the CKB ecosystem.

He also made two decisions that changed my week significantly:

- he suggested that this iCKB-based rotating savings concept could serve as my capstone project
- he extended my programme into August so I could research and refine the idea properly

That extension was important because I was no longer forced into immediately shipping the first draft of the concept.

Instead, I could treat this as a real design problem:

- Does this idea actually fit blockchain assumptions?
- Does it align with CKB rather than merely being "something that can be forced on-chain"?
- Can iCKB make the product stronger instead of just making it sound more crypto-native?

---

## Discussion With Phroi

Following Neon&apos;s advice, I pitched the idea to **Phroi** to get a more technical and ecosystem-grounded opinion.

This was probably the most valuable part of the week.

Phroi&apos;s main criticism was straightforward:

- crypto works best when the system stays **trustless**
- ROSCA-style systems usually begin with **trusted social relationships**
- translating that into crypto is difficult because the original model already assumes trust, coordination, and real-world commitment

He also pointed out that:

- these systems often involve a trusted leader or organizer
- fiat banking rails already introduce friction
- crypto can add even more friction if it does not remove the core trust problem
- related attempts or trust-token style systems have struggled before

That feedback forced me to confront the most important weakness in the idea:

the part I found socially intuitive may be exactly the part that makes it a poor fit for a trustless blockchain design.

In other words, if the application still depends on trusted actors to behave well, then putting it on-chain may not actually solve the deepest problem.

---

## Where I Stand Now

At the end of this week, I have **not** locked the capstone idea yet.

The ROSCA/iCKB concept was useful because it gave me something concrete to test, but the feedback made it clear that I need to either:

- refine it into something more genuinely trustless
- narrow it into a smaller problem that blockchain solves well
- or move to a different capstone idea entirely

So right now I am back in the design phase, but in a much better position than before because the weak assumptions have already been exposed early.

My current thinking is moving in one of two directions:

- something tied more closely to my **JVM / native Android** background
- or another **iCKB-related dApp** idea that fits CKB&apos;s strengths more naturally

This is not the kind of progress that produces a flashy demo immediately, but it is the kind of progress that prevents me from spending weeks building the wrong thing.

---

## What I Learned

- Reaching the end of a learning track is not just about finishing tutorials; it is about choosing a build direction that can survive technical criticism.
- A culturally familiar financial workflow does not automatically become a good blockchain application.
- "Can this be built on-chain?" is a much weaker question than "Should this be built on-chain?"
- Early feedback from people who understand the protocol deeply can save a lot of wasted implementation effort.
- If a project idea relies too heavily on trusted parties, then it likely needs to be reframed before it belongs on a trustless system.
- iCKB seems worth deeper study, especially if I want the capstone to feel CKB-native instead of generic.

---

## Reference Links

- [CKB Builder Handbook](../docs/CKB%20Builder%20Handbook.txt)
- [Exported discussion log](../docs/messages.html)

---

## Week 13

- Continue researching iCKB and related CKB-native product ideas
- Refine or replace the ROSCA concept based on the trustlessness concerns raised
- Narrow the capstone scope into something both realistic and technically aligned with CKB
- Decide whether to build around my JVM / Android strength or stay with a refined dApp direction
