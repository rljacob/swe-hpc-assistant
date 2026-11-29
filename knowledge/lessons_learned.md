# Lessons Learned

Insights, mistakes, corrections, and improvements discovered through interactions.

## Format

Document what worked, what didn't, and what was learned. Focus on actionable insights.

---

## Categories

### Performance Lessons
None yet recorded.

### Parallelism Lessons
None yet recorded.

### Language/Build Lessons

#### [2026-11-15] Flux-core build on chrlogin1 dependency gate
- The official Flux RHEL dependency script lists system packages including ZeroMQ, Jansson, LZ4, libarchive, hwloc, SQLite, Python development headers, cffi, and ply.
- On this user environment, system RPM development packages and Python cffi/ply are absent; the stock `autogen.sh` succeeds, but `configure` fails first while linking against the Spack Python 3.11 library.
- Do not run the upstream `yum install` script without root/admin approval; prefer an isolated Spack or user-prefix dependency stack under `/soft/climate` and explicitly set compiler/Python/pkg-config paths.


### Workflow Lessons
None yet recorded.

---

## Update History

### [2026-08-19] Initial Knowledge File
Created as part of swe-hpc-assistant scaffolding.

## [2026-11-22] MALI IG test on chrysalis_gnu: merge fix, MOAB-driver Zoltan clash

**Context:** Verifying a MALI merge on branch `next` (E3SM2) with `SMS*.ne30pg2_r05_IcoswISC30E3r5_gis4to40.IGELM_MLI.chrysalis_gnu.mali-landiceIG`.
**Key Information:**
- `.glcoff` etc. are case-dir suffixes (test-ids), not testmods; use `--test-id` for new instances.
- Build failure: merge left nested `if (nISMIP6OceanLayers>0)` / `if (importTF .or. importTFMask)` in `glc_import_mct` with one `endif` -> cascading gfortran "Expecting END IF" errors. Added `endif`.
- Default (MOAB driver) run segfaults in first Albany FO velocity solve: backtrace `Zoltan_Realloc <- Zoltan_LB_Partition <- velocity_solver_solve_fo_`. MOAB gnu build's bundled static Zoltan 3.901 preempts Trilinos 17.0.0 Zoltan used by Albany 2026.05.26. An older passing case had `-Wl,--exclude-libs,libzoltan.a` in chrysalis_gnu.cmake; not in current repo.
- MOAB `/lcrc/soft/climate/moab/chrysalis/gnu-develop-trilinos` is built against Trilinos 15.1.1/gcc 9.2.0 -> runtime `libzoltan.so.15 not found`; incompatible with Albany/Trilinos 17.
- `SMS_D_Vmct` (MCT driver) passes all phases.
- Don't `git add` conflicted files without asking (marks conflict resolved). Use $HOME not ~ in edit-tool paths.
**Follow-up:** Restore the exclude-libs workaround or get MOAB rebuilt against Trilinos 17.0.0/gcc 11.2.0.

## [2026-11-24] ERS failure triage for coupled MALI (BG) tests

**Context:** ERS_Vmct_Ld3.ne30pg2_r05_IcoswISC30E3r5_gis4to40.BGWCYCL1850.chrysalis_gnu.allactive-landiceBG at commit 8c677b2a8d (MALI dev update PR #9149), custom PE layout 512x1 ROOTPE=0. RUN PASS, COMPARE_base_rest FAIL.
**Key Information:**
- Only cpl.hi differed; only 8 g2x_* fields (icemask, ice_covered, topo, lithop, dztbot, Fogg_rofi) -> MALI state diverges in the first step after restart.
- Where to look: TestStatus.log for compare section; `run/*.cprnc.out` `RMS` lines; glc.log.* (base run = earlier timestamp, rest run = later).
- glc.log "Generating new external velocity solver FEM grid." shows when Albany FEM grid is rebuilt. In base run it was rebuilt every daily step; in restart run no solve at init (velocity read from restart), first rebuild after step 1.
- PR #9149 changed config_always_compute_fem_grid default .true. -> .false.; suspect but not confirmed (base run regenerated grid every step anyway).
**Follow-up:** Rerun with `config_always_compute_fem_grid = .true.` in user_nl_mali (namelist-only) and/or with default PE layout to isolate.
- [2026-11-24 update] User confirmed failure is new (passes before PR #9149) and is not PE-layout related. Rerun with `config_always_compute_fem_grid = .true.` gave IDENTICAL cprnc RMS values -> FEM-grid default change (629f31cfaa) ruled out; namelist change reverted. Merge 8c677b2a8d^1..^2 has ~170 MALI commits (calving, margin extension, time-avg restart rework, FastIsostasy, data-mode masks). Next: bisect the merge's MALI history (needs model rebuild ~5 min + 11 min run per step on 8 nodes).
- [2026-11-24 update] Same commit 8c677b2a8d: ERS_Vmct_Ld3.ne30pg2_r05_IcoswISC30E3r5_gis4to40.IGELM_MLI.chrysalis_gnu.mali-landiceIG at 128x1 (2 debug nodes, ~4 min run) PASSES COMPARE_base_rest. mali_in differences BG vs IG are only the ocean-forcing options: BG has config_basal_mass_bal_float='ismip6', config_front_mass_bal_grounded='ismip6', nismip6oceanlayers=30, ocean_data_extrapolation=.true., use_3d_thermal_forcing_for_face_melt=.true.; IG uses 'file'/'none'/0/.false./.false. -> BG restart bug is very likely in the ocean thermal-forcing / ismip6 melt / extrapolation path (e.g. e3729b9fcd glc_comp_mct import gating, 1757d230d9 openOceanMask, ismip7 melt commits). FEM-grid changes are exercised in both, so less likely. Debug runs: "Non-ocean cells removed from orig3dOceanMask" warning appears 3x in BG base run but 1x in rest run.
- [2026-11-24 update] Reverting e3729b9fcd (glc_comp_mct thermal-forcing import gating) in worktree E3SM2-revert-e3729b9 (branch jacob/mali/test-revert-e3729b9fcd) did NOT fix BG ERS; identical RMS. LESSON: that commit only gates on ismip6ShelfMeltActive/extrapOceanDataActive, both of which are ACTIVE in BG, so the revert is a no-op for this config -- should have checked package activation before spending a 1 h build/run cycle. Before reverting a suspect, confirm its changed code path actually executes differently for the failing config.
- Worktree tips (E3SM, GPFS): `git submodule update --init` from GitHub over ssh stalled on cime for 30 min. Faster: for each submodule populated in the main checkout, `git -C MAIN/p archive HEAD | tar -x -C WT/p`, then add .git via `git clone --shared --no-checkout $(git -C MAIN/p rev-parse --absolute-git-dir)` + `reset <sha>` (MPAS cmake requires core_ocean/cvmix/.git to exist). git archive omits some files (kokkos, gcam deps) -> `git checkout -- .` afterwards. A failed cmake configure leaves bld without a Makefile -> `case.build --clean-all`.
- Conflict-resolution lesson: when resolving with a regex over conflict hunks, check for structure (if/endif) whose other half lies outside the hunk; I left a dangling `endif` that gfortran flagged as "Expecting END DO". Verify by diffing the resolved subroutine against the pre-commit version.
- [2026-11-25] ROOT CAUSE FOUND: BG ERS failure from PR #9149 bisected to MALI commit 8e6ff3fcf4 "Only call calving on initial time for rate-based calving law" (in merge 706e4a1818 spatial-damage-threshold). BG uses config_calving='crevasse_depth' (threshold law) -> init calving call now skipped. Confirmed: 8c677b2a8d + revert of 8e6ff3fcf4 PASSES COMPARE_base_rest (branch jacob/mali/revert-8e6ff3fcf4 = c6402a6ca7 in worktree E3SM2-revert-e3729b9). Mechanism not yet characterized (which field depends on init calving call and isn't restored).
- Bisect method that worked for a big component-dev merge into next: test "next-parent merged with MALI-Dev first-parent commit X" (scripts ~/bisect_pr9149/checkout.sh + step.sh); git rerere for the recurring .gitmodules conflict; auto-cherry-pick later fix commits when an intermediate state is broken (dcd6696fa0 namelist lapse_rate abort; a59d5e4d6a damageCalving package segfault in crevasse_depth for e20535b5e1..8e6ff3fcf4). 8 runs total incl. 3 broken intermediates. Use addr2line -f -e bld/e3sm.exe on backtrace addresses to get routine names from gfortran ??? traces.
- Chrysalis queue note: an 8-node compute job sat in queue 12:09->19:33 (7.4 h) on 2026-11-24; debug (<=20 nodes, 4 h) turned around 8-node 11-min jobs immediately. Prefer debug for bisect steps.
- [2026-11-25] Posted bisect summary to PR #9149 (merged, author mperego) as rljacob: https://github.com/E3SM-Project/E3SM/pull/9149#issuecomment-7156038831 ; body at ~/bisect_pr9149/pr9149_comment.md. Pinged matthewhoffman, xylar, mperego.
