# Can an influence fade away and still settle the answer every time?

In [*Hebbian History*](https://isomorphismes.tumblr.com/post/26926731922/the-fathers-have-eaten-sour-grapes-and-their-childrens-t) (10 July 2012), a reader asks whether an ancestor’s influence could ever fade away, amending that to *arbitrarily small*. The reply mentions a decaying autoregression, then offers a different picture. An income of ten guineas opens 1,000 opportunities. Anything less opens three. In November the [response functions essay](https://isomorphismes.wordpress.com/2012/11/28/self-as-function/) linked back to this exchange in the middle of a sentence about the people you would come to meet if you had more money.

Try both suggestions at once. Start one income at nine, another at eleven. Every year move each halfway from where it is to ten. Reapply the rule each year.

| Year | Lower | Higher | Difference in opportunities |
| --- | --- | --- | --- |
| 0 | 9 | 11 | 997 |
| 1 | 9½ | 10½ | 997 |
| 2 | 9¾ | 10¼ | 997 |
| 3 | 9⅞ | 10⅛ | 997 |

After *n* steps the incomes are ten minus and ten plus 2 to the power −*n*. However small a separation you specify, eventually they will be closer and remain so. The difference in counts will never change. Applying the rule to the limiting incomes instead gives 1,000 apiece.

There is something contrived about this answer. Move the cutoff a fixed amount either way and eventually the difference vanishes. Rounding the incomes to the nearest penny would also spoil it.

Now let meeting the cutoff once admit somebody to a class where they can qualify for work. Assume one takes it and obtains a credential. Set both incomes to nine from the second year on. They have identical incomes and different credentials. Changing the income cutoff now needn’t do a thing about it. The distinction survives for an entirely different reason. A researcher who looked only at persistence in the outcome could have a very wrong idea of which rule to change.

## How much of the past does the calculation need?

[The two assignments in de-finetti issue 5](https://github.com/isomorphisms/de-finetti/issues/5) provide a second experiment. The numbers in that question are invented. A worker is assisting or leading. Both assignments earn credit. The question asks about the order in which the assignments were done.

Let *p* be the probability of leading in this stipulated model. Assignment *a* gives a quarter probability of leading to an assistant and three quarters to a leader. Thus *a* carries *p* to ¼ + *p*/2. Assignment *b* sends either role to a quarter. Read words from left to right.

Write the first rule as **halve the distance from a half, staying on the same side**. For the second, start over at a quarter.

- With no *b*, after *n* occurrences of *a* the answer is ½ + (*p* − ½) / 2ⁿ. This includes the empty word.
- With at least one *b*, count only the *a*’s after the last *b*. If that count is *k*, the answer is ½ − 1 / (4 × 2ᵏ). It no longer depends on *p*.

To recover the full transition matrix take the answers at *p* = 0 and *p* = 1. These are its two leading entries, one in each row. Subtract each from one to get the assisting entries.

Suppose the credit office already gives us the total counts of *a* and *b*. Among words with *m* copies of *a* and *n* copies of *b*, where *n* is positive, **exactly m + 1 different products** occur. Put *m − k* copies of *a* first, then all the *b*’s, then the last *k* copies of *a*. This realizes every final run from zero through *m*. The answers strictly increase with *k*. Any further record that suffices must tell all these cases apart. The count of the final run does exactly that. With no *b* there is only one word for given credits.

One can also recover exactly what the credit counts fail to distinguish without starting with a candidate summary. Two words are equivalent for this purpose when their products agree for both starting roles. With no reset there is a positive difference between the rows. With a reset the rows coincide. Within each family the formula above separates the different lengths that matter. These are the classes for the entire product, including its effect on a worker who never followed that particular career.

## Can we remember only the last few assignments?

Pick a fixed positive integer *r*. Two words with the same last *r* assignments give identical answers if that ending contains a reset. Otherwise those *r* halvings leave their leading probabilities at most 2⁻ʳ apart. The statement holds even with different initial probabilities. Every common continuation can only shrink the difference or wipe it out. This is a uniform approximation with an explicit error.

No fixed *r* gives exact products even when the credit office cooperates. Compare an *a*, a *b*, then *r* more *a*’s with a *b* followed by *r + 1* copies of *a*. Same credits. Same last *r* assignments. Distinct products.

For a different question one bit suffices. Has there ever been a *b*? That settles whether the law has completely forgotten the initial role. And if the only question is whether either role can occur after a nonempty word, even the bit is unnecessary. Every step gives positive probability to both roles.

Now invent a supervisor who calls somebody eligible whenever the calculated chance of leading is at least one half. Start one worker in each role and give them the very same string of *a*’s. After any positive finite number both can be leading. The supervisor’s answers always differ, however far out we go. We had to invent this supervisor. Nothing in the transition law requires a person to impose a cutoff.

## What had to be assumed?

These products propagate the distribution along a prescribed word if each assignment’s conditional law, given the past, depends only on the present role and that assignment. If later assignments are offered in response to earlier outcomes, learning the whole word can itself give evidence about those outcomes. Simply fixing a word in advance and conditioning on having observed it are different experiments.

For example, offer *b* tomorrow exactly to workers who lead today. Seeing tomorrow’s *b* settles today’s role. Assigning tomorrow’s *b* in advance doesn’t. For this particular *b*, even that difference will have disappeared from the distribution of tomorrow’s role after the reset.

A last qualification about possibility. The income example stipulates a menu. The role example stipulates a mechanism. Neither tells us when someone first thought of doing a job. The sentence that linked the two blog posts was about whom he might meet.
