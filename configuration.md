# Configuration

## Server Config (`config/server_config.lua`)

```lua
Config = {}

-- Starter horse given to new characters
Config.StarterHorse = true                              -- Enable/disable starter horse
Config.StarterHorseModel = 'a_c_horse_mp_mangy_backup'  -- Horse model hash
Config.StarterHorseStable = 'valentine'                  -- Starting stable location
Config.StarterHorseName = 'Starter Horse'                -- Default horse name
```

## Client Config (`config/client_config.lua`)

```lua
Config = {}

Config.TebexLink = "https://your-store.tebex.io"        -- Your Tebex store URL
Config.discordLink = "https://discord.gg/your-server"    -- Your Discord invite link

-- Skin loading function (uses rsg-appearance export)
SkinFunction = function(skinData, ped, clothesData)
    exports['rsg-appearance']:ApplySkinMultiChar(skinData, ped, clothesData)
end
```

## Character Slots (`config/shared_config.lua`)

Each character slot is defined in `Config.Characters`. You can add or remove slots as needed.

```lua
Config.Characters = {
    [1] = {
        ped = nil,
        skin = {
            clothesData = {},
            skinData = {},
            sex = nil,
        },
        camSettings = {
            cam = nil,
            fov = 20.0,           -- Camera field of view
            offsetX = 8.0,        -- Camera X offset from ped
            offsetY = 2.5,        -- Camera Y offset from ped
            offsetZ = 1,          -- Camera Z offset from ped
        },
        randomPeds = {             -- Random ped models for empty slots
            "cs_unidusterjail_01",
            "cs_mp_cripps",
            "cs_valprostitute_02",
        },
        scenarioData = {
            startCoord = vector4(-799.465, -1369.105, 43.540, 4.599),  -- Ped spawn location
            walkTo = vector4(-802.178, -1253.551, 43.457, 351.132),    -- Walk destination
            horseSettings = {      -- Optional: horse mount
                horse = nil,
                horseHash = `A_C_HORSE_AMERICANSTANDARDBRED_BLACK`,
                horseCoord = vector4(-799.946, -1365.228, 42.558, 0.541),
            },
            -- Optional: idle animation after reaching walkTo
            -- animation = {
            --     dict = "amb_rest_lean@world_human_lean@wall@right@male_b@idle_a",
            --     name = "idle_c",
            --     flag = 17,
            -- },
        },
        reactData = {
            locked = false,        -- true = requires Tebex unlock
            empty = true,
            firstName = nil,
            lastName = nil,
            lastLogin = nil,
            isDead = false,
            id = nil,
            jobLabel = nil,
        }
    },
    -- [2] = { ... },
    -- [3] = { ... },
}
```

## Slot Properties

| Property | Type | Description |
|----------|------|-------------|
| `camSettings.fov` | number | Camera zoom level (lower = more zoomed in) |
| `camSettings.offsetX/Y/Z` | number | Camera position offset relative to the ped |
| `scenarioData.startCoord` | vector4 | Where the ped spawns (x, y, z, heading) |
| `scenarioData.walkTo` | vector4 | Where the ped walks to after spawning |
| `scenarioData.horseSettings` | table/nil | Optional horse mount configuration |
| `scenarioData.animation` | table/nil | Optional idle animation (dict, name, flag) |
| `reactData.locked` | boolean | Whether this slot requires a Tebex purchase to unlock |
| `randomPeds` | table | List of ped models to use for empty/locked slots |
