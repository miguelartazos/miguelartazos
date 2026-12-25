# TableMate · Picking up one card

[Back to my profile](https://github.com/miguelartazos)

When we play a board game, someone usually ends up handing out cards and resources to everyone else. I’d like to give that job to a small robot. The first thing it needs to do is surprisingly easy to get wrong. If I ask for one card, I don’t want the one underneath it coming along for the ride.

I’ve printed 11 parts for the first SO-101 arm and sourced six 12 V servos. Below is my **test plan**. I don’t have pickup results to report yet.

## Where should the cup touch the card?

My hunch is that lifting near a corner will peel the top card away from the stack. The trade-off is that a cup close to the edge might lose its seal. I want to count both kinds of failure.

| Position | What to check |
| --- | --- |
| Center | Does the next card come up with the first one? |
| Near a corner | Does the cup keep its seal as the card bends? |

First, try the cup by hand on a loose card to check that it picks up and releases. Then mark both contact points, keeping the full rim inside the card. Alternate between the two positions for ten attempts each. Reset the same stack each time and keep the cup, vacuum setting and contact time the same.

## Can the arm repeat it?

With the cup mounted on the arm, mark a pickup point and a target slightly larger than one card. Use the more promising position for 50 attempts. Count a success only if the arm lifts exactly one card and releases it fully inside the target on the first try without help.

For each attempt, log the contact point, number of cards lifted, landing position and any intervention. Film a few consecutive attempts so it’s possible to see where a miss starts.

My first target is **45 successful deals out of 50**. A double pickup and a card that slips halfway across the table both count as failures, but they point to different fixes. I’ll change one thing based on the most common failure and repeat the same test.
