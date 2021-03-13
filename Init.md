This is functions that should be run as part of the init.

---
Files:
---

***
**fn_detector.sqf**<br/><br/>
Handels mod detection for the logistics system. modified from original A3A variant by [Meerkat](https://github.com/SonorousMeerkat)
```
Author: Meerkat
  This file handles the detection of mods.
  Best practice is to detect the presence of a CfgPatches entry, but there are alternatives.
  To add a new mod, give it a hadMod variable with the rest, then add an if (isClass) entry like the FFAA one. (You could even copy/paste the FFAA one and replace its calls with the ones you need.)

Scope: All
Environment: Any (Scheduled Inherited from fn_initVarCommon.sqf)
Public: No
```
***