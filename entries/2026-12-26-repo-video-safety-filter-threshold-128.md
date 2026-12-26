---
title: "Three video safety filters raised from 64 to 128 likes, and deluxe category reasoning gated at 128 likes"
summary: "In the Dec 24 release (303c941a), three PTOS video safety filters raised their minimum like threshold from 64 to 128 likes, and deluxe PTOS category detection disabled reasoning below 128 likes."
date: 2026-12-26
source: repo
source_links:
  - https://github.com/xai-org/x-algorithm/compare/7e15606a396122627075f34345461fa9090c8ac2...303c941ad2758d42e51c1224782d25782e9dcdb6
  - https://github.com/xai-org/x-algorithm/commit/303c941ad2758d42e51c1224782d25782e9dcdb6
upstream_ref: 303c941ad2758d42e51c1224782d25782e9dcdb6
compared_to: 7e15606a396122627075f34345461fa9090c8ac2
confidence: high
---

# Three video safety filters raised from 64 to 128 likes, and deluxe category reasoning gated at 128 likes

## What changed

This catch-up entry covers a safety-filter change in upstream commit [`303c941a`](https://github.com/xai-org/x-algorithm/commit/303c941ad2758d42e51c1224782d25782e9dcdb6) ([compare `7e15606a...303c941a`](https://github.com/xai-org/x-algorithm/compare/7e15606a396122627075f34345461fa9090c8ac2...303c941ad2758d42e51c1224782d25782e9dcdb6)) that was not included in the [2026-12-24 entry](2026-12-24-repo-reply-spam-threshold-and-dont-like-rescore.md). First spotted by @ThePeterMick: <https://x.com/ThePeterMick/status/2136755354696335782>.

1. **Three PTOS video safety filters moved from a 64-like threshold to a 128-like threshold.**
   Previously, all three filters skipped videos below `grox_config.media_hydration.deluxe_fav_count_threshold`, which defaults to `64` in [`grox/config/config.py#L130`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/config/config.py#L130). In `303c941a`, all three switched to `HIGH_FAV_THRESHOLD`, which is `128` in [`grox/flows/ptos/constants.py#L25`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/flows/ptos/constants.py#L25):
   - [`grox/flows/ptos/task_safety_ptos_general_overlay_video_filter.py#L29-L30`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/flows/ptos/task_safety_ptos_general_overlay_video_filter.py#L29-L30)
   - [`grox/flows/ptos/task_safety_ptos_media_injected_adult_infrared_video_spam_detection_filter.py#L46-L47`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/flows/ptos/task_safety_ptos_media_injected_adult_infrared_video_spam_detection_filter.py#L46-L47)
   - [`grox/flows/ptos/task_safety_ptos_special_video_filter.py#L64-L65`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/flows/ptos/task_safety_ptos_special_video_filter.py#L64-L65)

   ```python
   if post.get_fav_count() < HIGH_FAV_THRESHOLD:
       return cls._skip(post, "not_high_fav")
   ```

2. **Deluxe PTOS category detection now turns off model reasoning below 128 likes.**
   - [`grox/flows/ptos/constants.py#L27`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/flows/ptos/constants.py#L27) adds `DELUXE_CATEGORY_REASONING_MIN_FAV = 128`.
   - [`grox/flows/ptos/task_safety_ptos_category.py#L53-L69`](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/grox/flows/ptos/task_safety_ptos_category.py#L53-L69) routes `SAFETY_PTOS_DELUXE` posts with fewer than `128` likes to `deluxe_low_fav_classifier` (`use_reasoning=False`), while posts at or above `128` likes continue using `use_reasoning=True`.

No numeric ranking weights changed in this commit.

## Why it matters for ranking (interpretation)

- **Higher bar before specialized video safety checks run:** Video posts with between 64 and 127 likes no longer trigger these three specialized PTOS video safety pipelines (general overlay video, special video, and media-injected adult/infrared video spam detection) until they reach 128 likes. Posts that would have been labeled by those checks now have a wider window before screening kicks in; conversely, false-positive labels from those pipelines will not fire on smaller video posts under 128 likes.
- **Lighter deluxe category classification below 128 likes:** Turning off reasoning on deluxe PTOS category checks below 128 likes looks like a compute-saving split, reserving slower reasoning passes for higher-traction posts.
- **What the code does not tell us:** Standard PTOS screening still exists separately, and live enforcement rules or downstream visibility actions for each label depend on production configuration not fully reflected in these filter constants.

## What to do differently

Nothing to change for normal video posts. Keep posting original, policy-clean video as usual; if a video crosses 128 likes, expect it to enter the full specialized video safety and deluxe reasoning checks.

## Confidence

**High** for the code facts: `HIGH_FAV_THRESHOLD = 128`, `DELUXE_CATEGORY_REASONING_MIN_FAV = 128`, and `deluxe_fav_count_threshold = 64` are literal constants in the diff. **Medium** for the practical impact on reach, because production model calibration and downstream label enforcement are outside these filter files.
