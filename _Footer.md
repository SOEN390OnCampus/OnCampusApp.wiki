## Sprint 6

| Refactoring Type | Commit | Reason |
|---|---|---|
| Extract Class | https://github.com/SOEN390OnCampus/OnCampusApp/commit/dc447eb | `MapsActivity` had grown to ~2,600 lines. Split into `EventBannerManager`, `GeoJsonMapLoader`, `RoutePickerController`, `LocationPermissionManager`, `RouteManager`, `IndoorNavigationController`, and `BuildingDialogManager` to separate concerns and make each class independently testable. |
| Extract Class | https://github.com/SOEN390OnCampus/OnCampusApp/commit/52a5247 | Routing and navigation logic was embedded in `MapsActivity`. Extracted into `RouteManager` to isolate responsibility and allow unit testing of routing independently. |
| Extract Method | https://github.com/SOEN390OnCampus/OnCampusApp/commit/2543250 | Location permission request logic was inlined inside a larger method. Extracted into `launchPermissionRequest()` to reduce method complexity flagged by SonarQube. |
| Extract Method | https://github.com/SOEN390OnCampus/OnCampusApp/commit/a06adef | Event banner click listeners, time status checks, and location handling were all in one method. Extracted into dedicated methods to improve readability and comply with SonarQube rules. |
| Encapsulate Field | https://github.com/SOEN390OnCampus/OnCampusApp/commit/550695e | Direct access to `globalEventsJson` was replaced with a setter method to enforce proper encapsulation, a SonarQube-flagged code smell. |
| Substitute Algorithm | https://github.com/SOEN390OnCampus/OnCampusApp/commit/255fcbb | Event time parsing logic was rewritten with a cleaner, more readable algorithm to improve clarity and reduce complexity. |
