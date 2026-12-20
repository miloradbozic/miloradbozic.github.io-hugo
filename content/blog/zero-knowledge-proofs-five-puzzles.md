+++
title = "Zero-knowledge proofs in five puzzles: how would you convince me?"
description = "Prove you know a secret without telling it. Five small puzzles, from two coloured balls to a Sudoku, each with a pause to think before the answer"
date = "2021-11-14T18:00:00+01:00"
menu = ""
draft = false
featured = false
share = true
comments = true
slug = "zero-knowledge-proofs-five-puzzles"
author = "Milorad Bozic"
tags = ["zero-knowledge", "cryptography", "puzzles", "explainer"]
note = "Retrospective: written in 2026 about a meetup talk I heard around 2021. The year is from memory."

+++

Around 2021 I went to a meetup where a mathematician gave a talk on zero-knowledge proofs. I do not remember her
name or the exact example she used. Two things stuck with me. First, the idea is not new: it comes from a 1985
paper by Goldwasser, Micali and Rackoff. Second, it had sat mostly in papers for decades, and blockchains were
the first place where people actually needed it.

The question a zero-knowledge proof answers sounds impossible at first. Can I convince you that I know something,
without telling you anything about it?

Below are five puzzles that I use when I explain it now. Each one ends with a question. Stop there and think
about how you would do it before you read the answer.

## Puzzle 1: two balls and a colour-blind friend

I have two balls. One is red, one is green, and otherwise they are identical. My friend is colour-blind, so to
him they look the same. I want to convince him that they really are different colours. I do not want to tell
him which one is red.

**How would you convince him?**

*Stop and think before reading on.*

### Answer

He takes both balls and holds one in each hand behind his back. In secret he flips a coin. Heads, he swaps the
balls between his hands. Tails, he leaves them. Then he shows them to me and asks: did I swap them?

I can see the colours, so I always answer correctly. If the balls were the same colour, I could not know, and
I would have to guess. A guess is right half the time.

One round proves little. Twenty rounds in a row, all correct, would happen by luck about once in a million tries.
After twenty rounds he is convinced.

And he still does not know which ball is red. He learned exactly one thing: they differ.

This puzzle already has the three parts every zero-knowledge proof has:

- **The verifier asks random questions** that the prover cannot predict (the coin).
- **An honest prover always passes**, and a cheater passes only by luck, which halves every round.
- **The answers reveal nothing** beyond the claim itself.

## Puzzle 2: the cave with a magic door

This one is from a 1989 paper with a lovely title, "How to Explain Zero-Knowledge Protocols to Your Children"
(Quisquater and others).

A cave is shaped like a ring. The entrance splits into two paths, left and right, and they meet at the back,
where a door blocks the way. The door opens only for someone who says a secret word. Peggy says she knows the
word. Victor wants proof, but Peggy will not say the word, and Victor must not hear it.

**How can Peggy prove she knows the word?**

*Stop and think before reading on.*

### Answer

Victor waits outside. Peggy walks in and takes one of the two paths, left or right. Victor cannot see which.
Then Victor walks to the fork and shouts which side she should come out from.

If Peggy knows the word, she can always come out of the side he asks for. If she went in on the wrong side, she
opens the door and crosses over. If she does not know the word, she can only come out of the side she went in.
She gets away with it only when Victor happens to call her side, so half the time.

Twenty rounds, twenty correct exits, and Victor is convinced. He never heard the word.

## Puzzle 3: where is Waldo?

You know the "Where's Waldo" books: a huge crowded picture and one small man in a striped shirt somewhere in it.
I say I found Waldo on a page. You do not believe me. If I point at him, I spoil the page for you.

**How do I prove that I found him, without showing you where he is?**

*Stop and think before reading on.*

### Answer

Take a sheet of cardboard much bigger than the book, and cut a small hole in it, just the size of Waldo.
Behind your back, I put the book under the cardboard so that Waldo shows through the hole. You see Waldo,
and nothing else of the page. Because the cardboard is much bigger than the page, you cannot tell where the
page is under it, so you learn nothing about where Waldo is.

This one is from "Applied Kid Cryptography" (Naor, Naor and Reingold, 1999). It shows the zero-knowledge part
in its purest form: you see that the thing exists, and the hole hides everything around it.

## Puzzle 4: I solved the Sudoku

I say I solved a hard Sudoku. You are still working on it and do not want to see my solution.

**How can I prove I have a valid solution without showing you a single number?**

This one is harder. Think for a minute about what "valid" means here, and how you could check it in pieces.

*Stop and think before reading on.*

### Answer

A valid solution means every row, every column and every 3x3 box contains the numbers 1 to 9 exactly once.
So I need to show you 27 groups of nine numbers, each group complete, without telling you which number sits in
which cell.

Using a deck of cards:

1. For every empty cell, I place three cards face down, all three with the number from my solution. For the
   cells the puzzle gave us, I place three cards face up with the given number, so you can see I used them.
2. You walk over the grid. For each cell, you decide at random which of its three cards goes to the cell's row,
   which to its column and which to its box. You collect them into 27 packets, one per row, column and box.
3. I shuffle each packet, so you cannot tell which card came from which cell. Then we turn them over.
4. You check that every packet contains exactly 1 to 9.

If my grid is wrong somewhere, some row, column or box has a repeated number, and that packet will show it.
If I tried to cheat by putting different numbers on the three cards of one cell, your random choice of which
card goes where gives you a good chance to catch it. And because each packet was shuffled, all you learn is
that every group is complete. That is exactly the statement "the solution is valid", and nothing more.

This protocol is from Gradwohl, Naor, Pinkas and Rothblum, 2007. I like it because it shows a pattern that real
systems use: split a big claim into many small checks, and hide how they connect.

## Puzzle 5: the video of the cave

Back to the cave. Victor was so impressed that he filmed all twenty rounds. On the video, Victor calls a side,
and Peggy comes out of that side, twenty times in a row. He shows the video to a friend.

**Should the friend be convinced that Peggy knows the word?**

*Stop and think before reading on.*

### Answer

No. Peggy and Victor could have agreed in advance which side he would call each time, and Peggy would simply
go in on that side. Or they could film a hundred rounds and cut out the ones where she failed. The video looks
exactly the same whether Peggy knows the word or not.

That sounds like a weakness, and it is the most interesting part. The video can be faked by someone who does not
know the word. So the video cannot contain the word. That is the precise meaning of "zero knowledge": everything
the verifier sees could have been produced without the secret. Victor himself is convinced only because he
picked the sides at random, live, and Peggy could not know them in advance.

So how do real systems give one proof that anyone can check later, without a live Victor? The answer is a trick
from 1986 by Fiat and Shamir. The prover commits to everything first, and the "coin flips" are computed from a
hash of that commitment. Change anything, and the hash, and so every question, changes. The prover cannot arrange
the questions in advance, because they depend on what was committed. That turns the conversation into a single
file that a stranger can verify on their own.

## What this has to do with computers

The puzzles are physical, but the structure carries over directly. Replace "I know the word" with "I know an
input that makes this program output X", or "this transaction is valid, but I will not show you the amounts".
The prover writes down the computation, commits to it, and answers random spot checks, arranged so that a single
wrong step shows up in almost every check.

The math to make that work for arbitrary programs is heavy, and making it fast enough took decades. That is why
the talk I heard said the idea had waited so long for real use. The first big production systems, like Zcash
launched in 2016, used it to keep transaction details private while still letting everyone verify them.

Years later I tried this on my own audio, with a zero-knowledge virtual machine on a laptop, and wrote about how
that went in [Can a zero-knowledge proof show a recording is not a deepfake?](/blog/zk-proofs-deepfake-provenance/).

## Sources

- Goldwasser, Micali, Rackoff, "The Knowledge Complexity of Interactive Proof Systems", STOC 1985.
- Quisquater, Guillou and others, "How to Explain Zero-Knowledge Protocols to Your Children", CRYPTO 1989.
- Fiat, Shamir, "How to Prove Yourself: Practical Solutions to Identification and Signature Problems", CRYPTO 1986.
- Naor, Naor, Reingold, "Applied Kid Cryptography or How to Convince Your Children You Are Not Cheating", 1999.
- Gradwohl, Naor, Pinkas, Rothblum, "Cryptographic and Physical Zero-Knowledge Proof Systems for Solutions of
  Sudoku Puzzles", FUN 2007.
- The two-balls puzzle is a common teaching example; I do not know who used it first.
