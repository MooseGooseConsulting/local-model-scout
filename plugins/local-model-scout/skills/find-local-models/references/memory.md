# Working out memory

Read this when neither the engine nor the author gives you a total. It suits any model that writes its output one token at a time, including many speech and vision ones, because their memory grows with the length of the input. For the rest, use the size of the weights plus the largest working memory anyone has reported at your input size.

You need the model's config file and the sizes of its weight files.

1. **Weights:** the files that load onto the card, plus any helper model used to speed up output, plus vision or audio parts. 1 GiB is 1.074 GB.
2. **Session memory (KV) for each token:** layers x 2 x KV heads x head size x bytes per value. A value is 2 bytes at 16-bit, 1 at 8-bit, and about 0.56 at 4-bit.
   - Count only layers that keep the whole input. Layers with a sliding window stop at the window size. Recurrent layers keep a small fixed amount.
   - Designs that compress KV or store an extra index need their own numbers. Look in the engine's docs.
3. **KV for one user:** that x the input length you need, plus the fixed parts.
4. **Everything else:** engine and working space. Take it from a measured total for a similar setup. If there isn't one, allow 2 to 4 GiB per card and call it a guess.
5. **Users that fit:** what's left after 1 and 4, divided by 3. The engine may have a lower limit.

**Several cards:** weights and KV are split, but "everything else" repeats on each. **Memory shared with the system:** leave room for the system and whatever else runs there. **Parts kept in system memory or on disk:** do the same sum there, and check how fast the link is, since those parts cross it all the time.

Try the sum on a setup somebody has measured. If you're more than about 10% off, find out why before you rely on it.

## How fast it could write

Writing one token means reading the active weights once, so without a drafter the limit is about memory speed divided by the size of those weights. Real speed is lower. If it's far lower, suspect the setup before the model.

A mixture-of-experts model needs room for all its experts but only reads a few for each token. It takes memory like its full size and writes like its active size.
