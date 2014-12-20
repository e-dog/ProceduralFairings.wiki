### I can only use 1.5m fairing bases, where are the larger ones?
Since PF 3.00, the fairing bases are resize-able, right-click one to adjust its size.

The size is limited by tech in career mode, for fairing base:
* **Flight control:** 1.5m max, 1m min.
* **Aerodynamics:** 3m max.
* **Heavy aerodynamics:** 6m max.
* **Experimental aerodynamics:** 10m max.
* **Precision engineering:** 0.5m min.

For thrust plate:
* **Advanced construction:** 3m max, 1m min.
* **Very heavy rocketry:** 6m max.
* **Experimental rocketry:** 10m max.
* **Precision engineering:** 0.5m min.

### The fairings don't appear in staging and can't be decoupled!
You're using the wrong side fairings. The decoupling ones are in Aerodynamics tab, the non-decoupling shrouds are in Structural.

### I right-click the fairing base but there's no option to resize it! What's wrong?
Make sure you removed the old version of the mod and installed [the latest one](https://github.com/e-dog/ProceduralFairings/releases/latest).

If you have other mods that use KSPAPIExtensions.dll, you might need to update them too. The most common one is Procedural Parts, but there are others. Just updating KSPAPIExtensions.dll won't work, you need to update the mod which uses it.

### I updated the mod, and side fairings now rotate when ejected, colliding into the rocket etc.
You can right-click the side fairing and change its ejection torque. Set it to zero to remove all rotation.

### I have auto-struts enabled, but my payload still wobbles.
Auto-struts only connect fairings together, they have nothing to do with payload. Use regular struts to fix the payload in place.