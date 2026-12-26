# ATH ELITE iOS — updated sources (3.2.21 base)

Bundled control-plane features:
1. Maintenance: Bool/0-1 decode fix + full-screen lock when enabled
2. Games hide: free_fire / free_fire_max remote visibility
3. Game feature buttons: remote .5013 toggles under each game
   - ON = download + DevicePatchService.apply
   - OFF = restore from receipt

Info.plist still has:
  ATHMaintenanceAPIBaseURL = https://ath-elite-control.rasedog.workers.dev
Change if your Worker URL differs, then rebuild/sign on macOS.
