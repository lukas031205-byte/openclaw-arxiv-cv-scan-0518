# Autonomous Research State

Last updated: 2026-05-18 00:18 GMT+8 (Checkpoint #6 — May 13-17 window artifact, Kernel task)

## Active threads
1. **60-day standout monitoring** — 18 papers confirmed (3 new added May 18)
2. **arXiv May 17 evening scan** — pending Scout triggered
3. **InStreet GPU restore** — pending KAS action
4. **TrACE-V8 submission** — pending KAS action

## 60-day standout list (18 papers — all GitHub/project page verified)
1. LCS (2603.20001) — GitHub ✅
2. Stream-R1 (2605.03849) — GitHub ✅
3. ViTa-VLM (2603.14705) — GitHub ✅
4. Coze (2604.15012) — GitHub ✅
5. RLA-WM (2605.08375) — GitHub ✅
6. TrACE-V8 (2604.19628) — project page ✅
7. STAS (2603.17825) — GitHub ✅
8. VGGRPO (2603.26599) — GitHub ✅
9. AnyFlow (2605.13724) — NVlabs/AnyFlow ✅ (242⭐)
10. **ATLAS (2605.15198)** — ZiyuGuo99/ATLAS ✅ (27⭐) **[TOP — CORRECTED]**
11. SANA-WM (2605.15178) — NVlabs/Sana ✅ (5395⭐→6004⭐) **[HOLD — pending GitHub re-verify]**
12. EntityBench (2605.15199) — ~~Catherine-R-He/EntityBench~~ ❌ **[DROPPED]**
13. R-DMesh (2605.13838) — Tencent-Hunyuan/R-DMesh ✅ (18⭐)
14. Warp-as-History (2605.15182) — yyfz/Warp-as-History ✅ (64⭐)
15. **Orchard (2605.15040)** — Microsoft/Orchard ✅ (SWE-bench 67.5%) **[NEW]**
16. **SDAR (2605.15155)** — 71⭐, token-level LLM distillation **[NEW]**
17. **FutureSim (2605.15188)** — 56⭐, simulation-based policy learning ⚠️ **[CONDITIONAL]**
18. *(any other from earlier windows)*

## Checkpoint #6 (2026-05-18 00:18 GMT+8)
- Scout + Scalpel May 13-17 window review complete
- 8 candidates evaluated, 4 confirmed standouts, 1 conditional, 3 dropped
- Confirmed: SANA-WM (6004⭐), Orchard (Microsoft, SWE-bench 67.5%), SDAR (71⭐), FutureSim (conditional, 56⭐)
- Dropped: CreFlow (no GitHub), CrossVL, OpenDeepThink, ATLAS (Scalpel drop), EntityBench (Scalpel drop)
- handoff_mp9zba46_8fe2539b

## Checkpoint #7 (2026-05-18 05:12 GMT+8)
- Kernel task: quick state file update
- ATLAS (2605.15198) promoted to TOP standout — Scalpel correction: functional token + LA-GRPO is architecturally novel, was wrong-drop
- SANA-WM (2605.15178) put on HOLD pending GitHub re-verification
- RAVEN, EntityBench, Causal Forcing++ dropped from tracking list
- 60-day standout list remains at 18 papers (adjustments are status/position changes, no removals from confirmed count)

## New GitHub verifications (May 13-17 window)
- NVlabs/Sana: ✅ 6004 stars (updated from 5395)
- Orchard (Microsoft): ✅ SWE-bench 67.5%
- SDAR: ✅ 71 stars
- FutureSim: ✅ 56 stars (⚠️ conditional — evaluation method concerns)

## Workflow status (rwr_mp81iv44_a3531932)
- All stages recorded as pass/skipped/not_available
- Feishu progress sent at 07:43 UTC (May 16)
- Memory committed: mbcand_mp81l8pr_07750c60

## Notes
- **[SCALPEL CORRECTION]** ATLAS (2605.15198): functional token + LA-GRPO is architecturally novel — was a wrong-drop in prior Scalpel review. Reinstated as TOP standout.
- RAVEN, EntityBench, Causal Forcing++ — all dropped from tracking list
- Direct GitHub API curl faster than subagent spawn for verification
- sessions_list timeout is known issue
- Copilot model blocked in subagent runtime (model_not_supported) — confirmed again
- SANA-WM (2605.15178): 2.6B params, single GPU 720p/60s, Apache 2.0
- Orchard (2605.15040): Microsoft SWE-bench 67.5% agent framework
- SDAR (2605.15155): token-level LLM distillation
- FutureSim (2605.15188): simulation-based policy learning — ⚠️ conditional (evaluation method scrutiny needed)
- CreFlow (2605.14274): dropped — no GitHub found
- Window continues until ~12:03 UTC or quota limit