# History of OliThink

OliThink is an open-source chess engine written in C by Oliver Brausch. Its predecessors date back to the 1990s. The project explores chess engine design with a compact implementation and an emphasis on mobility-based evaluation.

## Early versions (1997–2004)

- **1997:** OliPow 2.2e, a predecessor of OliThink.
- **2003:** OliThink 3.0.6. Version 3 was a complete rewrite.
- **19 September 2003:** OliThink 4.1.1, a new implementation using bitboards, as recorded in its source header.
- **29 October 2004:** An early version of OliThink 5 was presented in the Winboard Forum. Version 5 was again a complete rewrite.

The dates of the early versions are based on surviving source headers and contemporary forum records, rather than the dates of later Git imports.

## OliThink 5 and move generation (2007–2008)

During the development of OliThink 5, a method for generating sliding-piece attacks was developed independently. It was initially called *Magic Move*. It was later identified as an independent development of the approach known as Kindergarten Bitboards.

The source header of OliPerft 1.0.1, dated 1 January 2008, records the original name. In the contemporary Computer Chess Club discussion of OliPerft, Gerd Isenberg and Oliver Brausch discussed the implementation and possible improvements.

OliThink 5 generates legal moves directly and uses an evaluation function based primarily on mobility, with a limited number of additional chess-specific terms.

## Exchange with other engine developers (2008)

In two TalkChess posts dated 2 April and 4 September 2008, Tord Romstad, the author of Glaurung and later a co-author of Stockfish, described the influence of OliThink's source code on his understanding of bitboards and referred to its direct legal move generation.

These exchanges document the sharing of programming techniques among open-source chess engine developers. They do not establish that Stockfish's move generation or search was derived from OliThink.

## A reference in early Stockfish releases

Stockfish 1.8 (2010) credits OliThink via Beowulf in the comment preceding `Bioskey()` in `src/misc.cpp`. Stockfish 2.1.1 (2011) also credits OliThink, Beowulf and Greko in the comment preceding `input_available()`.

Both functions check for pending console input without blocking. This is a platform-dependent infrastructure routine rather than part of the chess algorithms.

## Continued development

The [OliThink repository](https://github.com/olithink/OliThink) preserves successive versions of the engine. A [Java port of OliThink 5](https://github.com/olithink/olithink5Java) is available in a separate repository.

The original design goal remains a compact chess engine with a relatively small amount of explicit chess knowledge.

## Sources

- Contemporary source headers for OliPow 2.2e (1997), OliThink 3.0.6 (2003), OliThink 4.1.1 (19 September 2003) and OliPerft 1.0.1 (1 January 2008).
- [OliThink — Chess Programming Wiki](https://www.chessprogramming.org/OliThink), including its index of contemporary forum posts.
- Oliver Brausch, *OliThink 5*, Winboard Forum, 29 October 2004.
- Oliver Brausch and others, [OliPerft with divide Option as Pre Version for OliThink 5](https://www.talkchess.com/forum/viewtopic.php?t=18590), Computer Chess Club, December 2007–January 2008.
- Gerd Isenberg, [Re: OliPerft with divide Option as Pre Version for OliThink](https://www.talkchess.com/forum/viewtopic.php?p=165846#p165846), TalkChess, 31 December 2007.
- Tord Romstad, [Re: Glaurung's loss against OliThink](https://talkchess.com/viewtopic.php?p=182570#p182570), TalkChess, 2 April 2008.
- Tord Romstad, [Re: checks in q-search.](https://talkchess.com/viewtopic.php?p=215361#p215361), TalkChess, 4 September 2008.
- [Stockfish 1.8 — src/misc.cpp](https://sources.debian.org/src/stockfish/1.8.0-4/src/misc.cpp), Debian Sources.
- [Stockfish 2.1.1 — src/misc.cpp](https://sources.debian.org/src/stockfish/2.1.1%2Bgit20111006-2/src/misc.cpp/), Debian Sources.
