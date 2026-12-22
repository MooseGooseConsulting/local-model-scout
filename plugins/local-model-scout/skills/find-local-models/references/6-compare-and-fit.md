# 6. Compare and fit

You have several ways to run this. Put them side by side, work out the memory for each, then choose.

## Line them up
One row each. This table goes at the top of the machine page.

| Option | Checkpoint and weight quant | Drafter | Engine | KV quant | Sessions x context | Memory used | Speed | Measured by, on what |
|---|---|---|---|---|---|---|---|---|

If the machine already serves something, that's the first row, with its real settings and its measured speed. Otherwise you can't say the new one is better.

The same model usually comes in several quants. List the ones that matter as their own rows: who made it, how many bits, and whether this engine runs that format fast. A gap in the table means you haven't finished reading that repo.

## Work out the memory
Do this for each row. You need the model's `config.json` and the sizes of its files.

1. **Weights:** the size of the files that load onto the card. Divide GB by 1.074 to get GiB.
2. **Drafter and vision:** the same, if they're separate.
3. **KV for one token:** layers x 2 x `num_key_value_heads` x `head_dim` x bytes per value.
   - Bytes per value: BF16 is 2, 8-bit is 1, 4-bit is about 0.56 with its scales.
   - Count only the layers that keep the whole context. Sliding-window layers stop at `sliding_window` tokens. Linear or recurrent layers keep a small fixed amount per session.
   - Some sparse-attention models also store index keys, or skip rows on some layers. If the engine publishes KV size per token, use that and check yours against it.
   - Models with `kv_lora_rank` (DeepSeek style) store less: layers x (`kv_lora_rank` + `qk_rope_head_dim`) x bytes.
4. **KV for one session:** that x context length, plus the fixed parts.
5. **Everything else:** engine, compiled code, working space. Use what the author measured. If there's nothing, allow 2 to 4 GiB per card and say it's a guess.
6. **Sessions that fit:** (usable card memory - weights - drafter - everything else) / KV for one session. The engine's own limit may be lower. Give both.
   Watch for shared space. "512K x 32" can mean 32 sessions sharing 512K tokens, which is two full 256K sessions. The code or config that sizes the KV space will tell you.

**Several cards:** weights and KV split between them, but "everything else" repeats on every card. **Memory shared by CPU and GPU:** count what stays locked in memory apart from file cache, which the system can take back. **Parts in RAM or SSD:** do the same sum for RAM, and count what gets read back for each token, since that sets the speed. It all crosses the card's link, so find out how fast that link is. An external card or a narrow slot can rule these recipes out.

**Check it** against any total the author measured. If you're more than about 10% off, find out why before going on.

### Example: Muse Glimmer 1.5 30B, NVFP4, on a 32 GB RTX 5090
Basalt's docs list the same 3.7 KB per token for this model, so the sum is right.

| | Sum | Result |
|---|---|---|
| Weights | 17.43 GB / 1.074 | 16.2 GiB |
| Drafter | 1.87 GB / 1.074 | 1.7 GiB |
| KV per token | 13 global layers x 2 x 2 heads x 128 x 0.56 | 3.7 KB |
| One 256K session | 3.7 KB x 262,144, plus 0.12 for the 39 sliding layers and the drafter | 1.0 GiB |
| Everything else | author measured 30.1 in total, 8.1 of it KV | 4.0 GiB |
| Sessions that fit | (30.1 - 16.2 - 1.7 - 4.0) / 1.0 | 7 or 8 by memory; the recipe's limit is 4 |

## Choose
Go by what the machine page says it's for. First drop anything that can't hold the sessions it needs. Then weigh quality, speed at the context lengths you'll really use, and how good the evidence is. Say in a line why each of the others lost.
