# Troubleshooting

## Characters appear invisible or naked

- Ensure `rsg-appearance` is running and the `ApplySkinMultiChar` export is available
- Check that `playerskins` table has valid skin data for the character
- The resource includes a `baseModel()` fallback that applies basic body parts when no skin data exists

## Character selection doesn't open on join

- Verify the resource is ensured after `rsg-core` in `server.cfg`
- Check that `weathersync` is running (required for time sync)
- Look for errors in the server console during the loading phase

## NUI appears frozen or unresponsive

- All NUI callbacks must call `cb()` — this has been fixed in V2
- Check browser console (F8) for JavaScript errors

## Slot unlock not working

- Verify the transaction ID was created via `purchaseslot` command
- Check `cas_multichartebexids` table to ensure the ID exists and `used = 0`
- Ensure `cas_slots` table exists in your database

## Logout command not working

- The `logout` command now properly calls `RSGCore.Player.Logout()` on the server before returning to character select
- Ensure no other resource is overriding the `logout` command
