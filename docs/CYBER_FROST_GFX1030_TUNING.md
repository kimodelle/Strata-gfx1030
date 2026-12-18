# Cyber-Frost speed tuning on gfx1030 (RX 6800)

Measured on 17-18 December 2026 on one Radeon RX 6800 16 GB (gfx1030), 32 GB RAM,
Qwen4-35B-A3B Cyber-Frost (custom pack, `Q2_K_XL` trunk + `PLE-Q4` table), 256K context.
Engine: fork `0.1.75.2-linux-x86_64-hip-fork-gfx1030` (`main` at `11350d1` plus local
host-immune and GDN guard patches), Terminal Control 0.1.82-0.1.84.
This page lists settings only. The model files, custom pack, MTP draft layer and install
config are separate prerequisites.

## Preset `Cyber-Frost-256k-q4_0`

| Setting | Value |
|---|---|
| Context | `--context 256k` (262,144 tokens) |
| KV cache | `--kv q4_0` |
| VRAM reserve | `--vram-reserve-mib 32` |
| Drafting | `--mtp on --drafting mtp`; depth `--spec 3 --spec-min-p 0.5` from install config |
| Batch | `--parallel 1 --prefill 8192`, `--vision off`, `--tune skip` |
| KV residency | `--kv-resident 0 --mtp-window 0` |
| Conversation cache | slots `4`, MiB `4096`, min-free-mib `6144`, min-tokens `16000` |
| Host env | `GPU_PINNED_MIN_XFER_SIZE=1048576` |
| Fork host env | `STRATA_HOST_IMMUNE=1` (fork-only patch; mainline ignores it) |
| rocBLAS table | `STRATA_ROCBLAS_TUNING=<fork>/terminal/tools/hip` |
| Port / access | `--port 8080 --access lan` |

```bash
strata launch --family qwen4-35b-a3b --model UD-IQ3_XXS \
  --model-path "$HOME/models/Cyber-Frost-UD-IQ3_XXS" --custom-label Cyber-Frost \
  --context 256k --kv q4_0 --vision off --mtp on --drafting mtp --parallel 1 \
  --set prefill=8192 --set vram-reserve-mib=32 --set kv-resident=0 --set mtp-window=0 \
  --set conversation-cache-slots=4 --set conversation-cache-mib=4096 \
  --set conversation-cache-min-free-mib=6144 --set conversation-cache-min-tokens=16000 \
  --set GPU_PINNED_MIN_XFER_SIZE=1048576 --set STRATA_HOST_IMMUNE=1 \
  --set STRATA_ROCBLAS_TUNING="$HOME/Strata-gfx1030/terminal/tools/hip" \
  --tune skip --access lan --port 8080 \
  --save-preset "Cyber-Frost-256k-q4_0" --yes --no-tui --restart
```

Do not pass `--set spec` for Qwen4 MTP; the launcher strips it.

## Why these settings

- `--kv q4_0` plus 32 MiB reserve cuts KV and draft memory enough to keep all 10,240 experts
  in VRAM (10,186-10,194 slots) and keep the zero-doorbell token path on. Free VRAM is only
  204-236 MiB after load; the low-VRAM warning is expected.
- Do not add `--mtp-draft-vocab`. It costs 65-170 MiB, drops expert slots and turns off
  zero-doorbell. Short decode falls to 116-118 tok/s (English subset) or 109-118 tok/s (default).
- `--vram-reserve-mib 512` loses about 461 expert slots and zero-doorbell: 108-111 tok/s short.
- Keep `--kv-resident 0`, `--mtp-window 0` and conversation parking on. This avoids the HIP
  conversation-restore crash (#6835).
- Use the fork engine. Mainline 0.1.84 ignores `STRATA_HOST_IMMUNE` and was 15.6-48.7% slower
  with the same preset in a standard-v1 run.

## Measured results (fork engine)

| Test | Result |
|---|---|
| Standard-v1 speedbench, 21/21 requests | short decode 112.6 tok/s; 4K prompt 1,994 tok/s, decode 111.6 tok/s; 16K prompt 2,087 tok/s, decode 118.7 tok/s |
| Warmed sweep | 124.0 tok/s short; 110.6 tok/s at 250K (int8 baseline 105.8-110.8 short, 87-88 at 250K) |
| Long-document QA | 7/7, same answers as int8; exact copy stress 8K-32K 16/16 |
| Long-document perplexity | no consistent rise (pooled x0.999, 95% CI x0.985-x1.013) |
| Mainline 0.1.84, same preset | short decode 95.0 tok/s; 4K prompt 1,022.5 tok/s; 16K decode 89.9 tok/s |

Limits: one card, one model, one conversation at a time. `q4_0` shifts token choice at deep
context: top-1 agreement with int8 is 87-89% at 64K-128K. Use `--kv int8` with 512 MiB reserve
if exact long-document precision matters more than speed.
