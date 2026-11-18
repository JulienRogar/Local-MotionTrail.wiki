# 1.0.1
(2026/11/18)
### Fixes:
* Fix of an issue when the target doesn't move as soon as the first frame, which could cause an error stucking the calcul.
* Fix of an issue when the pool was at size one which could cause an error stucking the calcul in multiple conditions.
* Fix of the logic when the target turns static for at least one frame:\
-Pool elements will correctly disappear by step until the target moves back instead of staying visible.\
-New pool elements also now get created when needed instead of by default.\
* Fix of an issue with the pool increasing it's actual elements size by one.

### New feature:
* Add of 'In-view only' feature (**Experimental!**). To enable via [public command InView()](https://github.com/JulienRogar/Local-MotionTrail/wiki#public-commands)\
-Should allow to detect when target is out-of-view and not create useless elements and calculs on those frames.\
The feature seems stable but doesn't yet correctly handle the frames when out-of-view and before going back in-view. This results in trail not being calculated on those two frames and getting interpolated wrongly on the frame back to view.\
\
-The feature also for now uses the viewport panel instead of the actual camera's borders. **Because of that, the feature is ignored when the active viewport panel during calculate doesn't use the system's camera** to prevent different in and out view frames.

### Small change:
* Pressing the `Clear element` button while no element duplicates exist for this system will now display a bottom viewport and print message instead of a warning message to prevent looking like an issue.

# 1.0.0
(2026/11/10)\
\
Release!