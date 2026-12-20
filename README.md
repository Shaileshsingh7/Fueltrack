# FuelTrack Android app (PWA)

## What's included
- CNG and petrol refill log with automatic amount calculation
- Trip log with petrol distance excluded from CNG mileage
- CNG consumption formula: CNG refilled and assigned to that trip + starting balance - ending balance
- Assign each fuel refill to a trip using the optional trip field
- Dashboard, fuel history, trip history, CSV exports and JSON backup/restore
- Local browser storage and basic offline caching when hosted

## Setup
1. Extract the ZIP.
2. Open `index.html` in a modern browser to test. Data is saved in that browser on that device.
3. To install as an Android PWA, host the files on an HTTPS static host (such as GitHub Pages or another free static host).
4. Open the HTTPS address in Chrome on Android and choose **Install app** or **Add to Home screen**.
5. Create a trip first, then add its fuel entries and select that trip in the fuel form.

## Important
- This first version stores data locally and does not sync between devices.
- Export a JSON backup regularly.
- Use comparable estimates for starting and ending CNG balances. Dashboard trip mileage is only meaningful when all fuel purchases for that trip are assigned to it.
- This is a starter app, not a native Play Store APK.

## Privacy
No account or cloud service is required. Data remains in local browser storage unless you export it.
