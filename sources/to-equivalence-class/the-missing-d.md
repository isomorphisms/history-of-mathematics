# The missing D

*A second reading of the isomorphismes archive, December 2026. [The first essay](essay.md) · [Sources](README.md)*

In [*Talking in Tuples*](https://isomorphismes.wordpress.com/2011/11/05/alphabet-space-order-set-intelligibility-reading-mathema/) you wanted to show that the order in which we write the members of a set doesn’t matter. Here is the example, with spaces normalized.

> {A, B, C, D, E, F, G}
>
> {F, C, E, G, A, B}

There’s a D missing.

How did I know to put it back? Removing the D from the first set would have worked just as well.

One paragraph later it would have made for a rather unfortunate alphabet. The next order you give includes D. You’re making a point about rearrangement. And I knew my alphabet when I arrived here. A great deal of the information I used to repair two lines of mathematics came from having some idea what you were trying to do.

If those had been attendance lists for successive days, the evidence of an absence might have been the only reason anybody kept the second list.

I’d like to look again at the question of what you knew before you had the mathematics for it. There’s a sense in which the answer here is embarrassingly easy. I could tell something was wrong and fix it without being able to define a set. The hard part for a mathematics of this is that I could equally well have caught somebody in the act of erasing the interesting observation.

## How much information did the alphabet need?

A few lines further down you decide that an ordered alphabet doesn’t say which letter comes after Q. You start adding operations. By the time you get to the pronunciation of Z you’ve practically given up on deciding how long the tuple should be.

Suppose everything about the letters is hidden except which comes before which. There’s just one letter after Q with no letter in between. You already supplied enough to recover R. Adjoining the instruction *next* could make the reader’s job easier without giving the mathematician any more freedom to choose its meaning. There’s an endpoint to watch. Z has no successor in that order. Deciding to wrap around would be a rule about how we’re going to use the alphabet.

Then there’s *zed* and *zee*. Give me the entire order and a perfect method of finding successors. I can keep both and change the pronunciation. Here you really would have to tell me something else.

So far, familiar mathematical housekeeping. But now give me an English speaker who can sing up to R to find the answer, and a second person who has to inspect a page of comparisons. The answer could be equally determined for both. In your [*Alphabet of Mathematics* notes](https://github.com/walnut-burgundy/alphabet-of-mathematics/blob/18e1a793e0d9fb03e899d2ce03e98d72f1a32f76/intuition.md) five years later, you wanted a glossary to help newcomers acquire associations that the notation supplied to people who’d spent years reading papers. Among the things the alphabet tuple lacked were things that could make it possible to use the facts it already determined.

It would take a peculiarly unhelpful glossary to tell somebody struggling to find R that the answer was unique.

## A writer changes his mind about leaving in mistakes

In [*Distance between Words*](https://isomorphismes.wordpress.com/2012/06/05/sound-keyboard-distance/) you give an example of a hand shifted over the keyboard. Most of a sentence comes out wrong. One mistake, you suggest. The number of characters to repair and the number of things that went wrong in producing them can be very different.

Then the post does something unusual. You announce that about halfway through writing it you stopped correcting your typing so that we could see what you did. You can no longer quite remember which keyboard you were using. You may have written in shifts.

A reader could locate an apparent deterioration in the writer at just the point where he’d become a more conscientious observer of his writing. And a copy editor who did an excellent job throughout could make the second half as useless for your purpose as the first.

That June you were willing to go to some trouble over a stranger’s hand, temper and keyboard to decide what you were seeing. By September [*Anti-signals*](https://isomorphismes.wordpress.com/2012/09/25/anti-signals/) was considering letting one misspelling dispose of a résumé. I’m interested in who gets the longer investigation. Even the answer “whoever interests me” is of some consequence if I get to be the one who offers the job.

Here’s what I would have liked you to try on the post. Preserve the struck keys and the corrections. Now compare these cases.

- I caught the mistake immediately and left it for you to see.
- I caught it immediately and put it right.
- I never saw it. My editor caught it.
- I caught it only because a reader asked why there were six letters in the second set.

What happened in the fourth case begins to interest me most. Perhaps I knew what a set was all along. Perhaps this was the first time I’d had to decide whether two lists under discussion were supposed to be made from the same stock. The question can be asked before anybody knows that *stock* is the word we’re going to need.

## Which circles are we allowed to move?

In [April 2011](https://isomorphismes.tumblr.com/post/4870732212/artistic-composition-as-graph-theory) you looked at Holger Lippmann’s circles and thought he couldn’t have switched a few of them without spoiling the composition. Your next example puts yellow in a corner. I nearly treated those as two illustrations of the same thing.

Switching preserves the stock. Adding yellow needn’t.

For a moment give the painter three yellow discs and three blue ones. He can lay them down in twenty ways on six places. If I tell you I have measured his response to every arrangement, you might reasonably ask what I mean by his response. Suppose we can agree on that, and even suppose I have a number in stable units every time.

Can I now tell you the effect of making place 2 yellow, other things equal?

I can’t. There is no second picture in the collection that differs from any given picture in just one place. The very expression *all twenty* concealed that difficulty. Add any multiple of “the number of yellow discs minus three” to my formula for his response. Every number I established survives. What I tell you about adding a yellow disc can change by as much as you like.

The useful surprise is how much can still be said about switching. In [the six-circle exercise](https://github.com/walnut-burgundy/statistics/blob/055de3bf3cb7bb62fb3369d175a32de7800fbd90/notes/three-yellow-circles/README.md), four choices can rule out every fixed sum of separate and pair contributions. There needn’t be a single numerical report of beauty. This was worth doing because it also corrects a leap in the post. Each spot can affect the contribution of every other spot through pairs alone. You can have a complete graph and need no terms above degree two.

If you run the experiment, it may turn out that the viewer first takes an interest in one corner because we keep putting different things in it. I’d want to know when he began watching that corner. Asking him in advance would be rather a poor way to find out.

## Two manuscripts touch

In [*One*](https://isomorphismes.wordpress.com/2012/12/30/one/) you named two things you were trying to write, *To Equivalence Class* and *Statistics for People Who Program Computers*. I hadn’t expected to find evidence of what they had to do with one another quite so far down in the writing of a programming lesson.

Three commits in [the statistics repository](https://github.com/walnut-burgundy/statistics/blob/95d40bd0a4ebf7eaa847c06d986214571e43be37/README.md#L244-L316) on 7 July 2016, in UTC, let us watch one passage assemble.

| Time | What came into the draft |
| --- | --- |
| [00:32](https://github.com/walnut-burgundy/statistics/commit/b72cf06f4fd83bcfccc682b42d7a6b33eecfbd95) | A link to your earlier regression lesson. |
| [00:35](https://github.com/walnut-burgundy/statistics/commit/7d17df3c4bd9c25eba20b16fff593166f7249f00) | Column names from a table of cities. |
| [01:08](https://github.com/walnut-burgundy/statistics/commit/171c8f8e0b950c48fbd17bf924906ea9e691a18f) | The suggestion of trying to impress a friend who knows little statistics with what you found out. |

Follow the first link by its surviving Tumblr post number, [41446182725](https://isomorphismes.tumblr.com/post/41446182725/regression-beta-p). In the opening sentence you’ve made *we can compare them* a hyperlink. It points to the tag `equivalence%2Bclass` on the old domain. The target no longer gives me the original collection. The choice of words to make clickable is still there.

In that post a rise in the price of beef raises a question about whether people already know how to cook a vegetarian meal. In the later city table the thirteenth column is called `women_score`. You’d wanted to check your own political stereotypes. By the end you entertain the possibility that you understand less than when you started. Try telling a friend the result, you suggest, and see how long you can go on answering elementary questions about what you mean.

What exactly did a city have to do to get another point in column thirteen? Could it do it without any woman being better off? Could the apparent difference between cities have been made by drawing municipal boundaries differently? Those are my questions. I found no report of a friend asking them or of an answer in the passage.

There is a remarkable reversal here. In the glossary the person who doesn’t recognize the notation needs an education. In the statistics lesson you’re proposing to consult him before trusting your own.

The link joins two interests. It doesn’t establish that the repository draft was the very manuscript you had in mind in December 2012. I haven’t found a completed *To Equivalence Class*.

## What the gatekeeper let in

[In 2014](https://isomorphismes.tumblr.com/post/99182876969/pullbacks) you reported a change in how you were able to think about all the matrices satisfying a condition. Trying to imagine them in succession, you couldn’t even finish the two-by-two case. Then you imagined a guard at a gate. Hand him any candidate. He can tell whether it gets in.

The example is unusually obliging. The rule at the gate is that the transpose times the matrix must give the identity. The accompanying description says that the orthogonal matrices are rotations.

Hand the guard the instruction *leave the horizontal coordinate alone and reverse the vertical one*. Do it twice and you’re back where you started. Its matrix is its own transpose. In it goes.

The instruction is a reflection. A plane rotation that leaves the rightward unit arrow pointing right would have to leave the upward arrow pointing up. This one doesn’t.

The guard was equipped to admit an example that the accompanying description left out. I don’t infer that you’d never thought of a reflection. There is a precise conflict between two things we can read on the page. The page can tell us that much without our having to reconstruct what you saw in your head.

The next step in the post was to carry an unfamiliar case over to a familiar one, do the work there and bring the answer back. Let’s try. Draw a square. Stretch the drawing horizontally by a factor of two. Turn it a quarter turn counterclockwise. Undo the stretch. Where does the rightward unit arrow end up?

It went two units to the right, then two units up. The last step changes only horizontal distances. So it’s still two units up. The guard refuses it. Every operation was invertible.

### Exactly how much freedom was there?

Here’s a small result about the proposed method. In a real Euclidean space of finite positive dimension, make an invertible linear change of drawing, apply **any** orthogonal transformation there, then undo the change. The old gate lets every result through exactly when the change of drawing is a uniform enlargement or reduction followed by an orthogonal transformation.

To see necessity, draw any two unit arrows on the original sheet. In the stretched drawing consider their images. If they had different lengths, an orthogonal transformation could take the first image into the direction of the second while preserving the first image’s length. Undo the drawing. You’d land on a multiple of the second unit arrow of length different from one. That fails the gate. Hence all unit arrows change length by one common factor. Divide it out. The remaining map preserves lengths and therefore inner products, since the squared length of the sum of two arrows determines their inner product once you know both lengths. Conversely the common factor cancels on the way back, leaving a composition of orthogonal maps.

There’s no trouble using stretched paper if we bring the measuring rule along too. On the stretched sheet a horizontal length of two now represents one. What failed was the privilege of going on using the same ruler in both drawings. In [*Automorphisms*](https://isomorphismes.wordpress.com/2013/03/10/automorphisms/) the physical example already keeps the axes perpendicular. The looser aside in the 2014 post about invertible maps invites a question the earlier example was better equipped to answer.

Which measurement did we carry with us when we switched from a claim about a city to a claim about a woman?

## The shirt in the margin

The opening of *Automorphisms* has a link on turning pants inside out. It leads to a [September 2010 bookmark](https://isomorphismes.tumblr.com/post/1230230544/inside-out) about a T-shirt. You saved [Ryan Budney’s answer](https://math.stackexchange.com/questions/2755/why-can-you-turn-clothing-right-side-out/3935) for a time when you might understand it. In a 2015 addition you tentatively report understanding something about how wide the openings can become.

I went one sentence beyond the passage you copied. Budney is asking how to make a garment that *can’t* be turned inside out. His example concerns a knotted surface with three boundary circles, the mathematician’s pair of pants. An ordinary T-shirt has four openings. What the surface permits considered in itself, and what can be done by moving it through the space around it, require different investigations.

A dated bookmark, an intervening use of its image for something else and the eventual return to put a qualification on an answer. That’s a better record of how somebody comes to understand a piece of mathematics than his list of completed prerequisites. He was getting some use out of the picture in the middle years.

## An unfinished question about the first time

The guard’s test was written down. We could have presented him with a mirror in 2014. He would have had written instructions about what to do with it. When I recognize a line of dialogue as false, what warrants supposing that anything corresponding to those instructions was there before I heard the line?

In [*People As Response Functions*](https://isomorphismes.wordpress.com/2012/11/28/self-as-function/) a person has something in common with a machine with a button nobody has pressed. Yet the very same essay entertains meeting people whose previous lives change you in ways you can’t now anticipate. Its last update asks what the manner of an introduction has done to the person one hoped to observe.

I put the following problem to a reader in [*Can you still read it the first way?*](https://github.com/isomorphisms/de-finetti/blob/ed64ace6832ae8f832d4b78086992b2c5d6257f5/two-readings.md). A sentence can be heard in two ways. After I give you the second reading, you can recover the first perfectly. What have I cost us?

I’ve lost the chance to learn whether you would have supplied the second reading, and perhaps a better one, if I’d kept my mouth shut.

The missing D is sitting at the top of this page. I told you where to look for it before you’d read the first sentence.
