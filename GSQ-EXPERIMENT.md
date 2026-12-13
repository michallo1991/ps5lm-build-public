# Experimental PS5LM GSQ-RCO build

Base: cobanov/PS5LM 95dc512, llama.cpp d2bceda3d, browser UI b12641.
This branch retains both existing IQ2 library profiles and adds a Qwen4 GSQ-RCO IQ3_XXS profile for the December 7 weights.

## Changes

- Local mixed-layout allocator inspired by [issue #154](https://github.com/cobanov/PS5LM/issues/154), not the unpublished original 0093. Reserve the worst-case ubatch for every group on a device if it fits, then distribute the remainder proportionally. Otherwise retain the original proportional allocator. This requires console validation.
- [PR #157](https://github.com/cobanov/PS5LM/pull/157), compact QSA state serialization and MTP layer count fix, pinned to 41205dbda952551f7b9788c9e3db4fcadf92d0b5.
- [PR #159](https://github.com/cobanov/PS5LM/pull/159), system/tools prefix cache with restoration guards, pinned to 6ae06b85b5d8800d5eb18588f45f262477986c7b. Each imported patch is verified against its Git blob hash before applying.
- Synthetic planner tests and static native build. No model or console execution in CI.

## First console trial

Use the original folder build as a fallback. Back up app-args.txt and env.txt before swapping the title. Remove any manual app-args override only after backing it up, to use the library planner.

Place these two files together in the models directory:
- Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf, exactly 15537914144 bytes; SHA256 6c9edd5ee7913f23bb57160408b0f9c7acf9d92354b84dcaba7bdbc0a0e5b033, from ISTA-DASLab.
- Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00002-of-00002.gguf: choose ONE PLE table from the following variants and rename the downloaded file (or copy the existing UD IQ4_NL shard). The planner identifies the PLE variant from its exact file size and checks the GGUF magic. It does not hash tens of GB on each library scan; the llama.cpp loader validates the actual tensor metadata at load.

| PLE | Exact file bytes | SHA-256 (official ISTA files) |
| --- | ---: | --- |
| [BF16](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/blob/main/ngram/Qwen4-35B-A3B-ngram-BF16.gguf) | 40960917696 | `7acac59cc1bc60d702b85cb99bee81f9912a011b91e6051f836af5d45f70ad49` |
| [Q8_0](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/blob/main/ngram/Qwen4-35B-A3B-ngram-Q8_0.gguf) | 21760487616 | `537fac733dd303202d4d13e517fd27eb0726b4e6452a45ae6540fa5db067ba0e` |
| IQ4_NL (existing UD shard) | 11520258240 | Verify against its original source. |

BF16 is the reference table used in the ISTA model card. Q8_0 saves disk space. IQ4_NL is the mixed-shard community option from issue #154, not the reference quantization. Do not overwrite or rename the existing UD shard in place; make a separate copy. The two official variants are verified against their Hugging Face raw LFS pointers. On Windows use `Get-FileHash -Algorithm SHA256 <path-to-gguf>` before transferring. For IQ3_XXS + BF16 the two files total 56498831840 bytes (~56.50 GB).

The base 0040 patch marks the Qwen4 PLE tensor TENSOR_READ_LAZY | TENSOR_READ_STREAM, reads only the needed rows using the actual tensor row stride and creates a graph input with the source tensor type. The planner therefore retains --moe-stream, -lm none and -lzm off for all three variants; it does not reserve the entire PLE file in RAM. BF16/Q8_0 row gathering and PS5 I/O performance still need real-device testing; the synthetic tests only verify selection, exact sizes, magic, and unchanged arguments. Existing IQ2 profiles intentionally still require IQ4_NL.

When changing PLE precision, stop PS5LM first. Do not reuse a persistent system/prompt cache from another table; use a different sys-cache-dir (e.g. syscache-gsq-bf16, syscache-gsq-q8) or start with an empty one. The library still expects the numbered second shard beside its first shard; a shared external PLE selector is a later change.

Start at 32k context, then 64k. Default experimental profile: q4_0 target KV, 6144 MiB expert cache, batch 256 / ubatch 128, MTP n=1 (draft q8_0, ubatch 32). 96k/128k and ubatch 512 are deliberately not default yet; the folder build may use slower pread rather than APR. If loading fails, use manual args with ubatch 16 and no MTP to isolate the allocator or revert to IQ2.

Prefix caching in the live slot is included. Persistent prefix storage is opt-in via manual args:
`--sys-cache-dir /data/PS5LM/syscache-gsq --sys-cache-mib 1024`.
Keep the directory private; it contains system/tool prompt state. Start with an empty directory on any model/build change. Do not enable persistent cache until a normal chat and MTP pass. Test same-prefix/new conversation, changed system, restart, and draft-KV change. Confirm full completions and tool calls through OpenCode.

The workflow builds a native title ZIP, not a PKG with embedded models. APR/package performance and memory are not guaranteed. Other models retain their previous planner parameters. No PR #162 patches are stacked because its MTP changes overlap the compact-state stack.
