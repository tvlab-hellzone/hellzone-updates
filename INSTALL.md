# HellZone install (fresh Kodi, one URL)

Build 0.3.29. Nothing here touches TV firmware; worst case is clearing
Kodi's data and running this again.

1. Kodi > Settings > File manager > Add source:
   `https://tvlab-hellzone.github.io/hellzone-updates/repo/`  name it `hellzone`
   (GitHub Pages mirror: raw.githubusercontent has no folder
   listing, so Kodi cannot browse it. Downloads still come from
   the raw URLs inside the add-ons.)
2. Settings > Add-ons > Install from zip file > hellzone >
   `repository.hellzone-0.1.1.zip`
   (allow unknown sources if Kodi asks)
3. Install from repository > HellZone Repository > Program add-ons >
   HellZone Installer > Install
4. Run HellZone Installer > Install HellZone build > confirm.
   It downloads and checks everything before changing anything,
   then installs. Restart Kodi when it asks.
5. Sign in: Settings > Add-ons > My add-ons > Program add-ons >
   HellZone Sign-in > Configure.
   Updates later: same place, Update tab > Update HellZone.
   Boot splash, stock Kodi switch and rollback: same place, HellZone
   tab. Stock = stock skin + splash off, add-ons/logins kept,
   reversible. Roll back last install undoes the last install.
