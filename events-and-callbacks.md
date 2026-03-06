# Events & Callbacks

## Client Events

| Event | Description |
|-------|-------------|
| `cas-multicharacter:LoadFromThirdParty` | Opens the character selection screen (for use by other resources) |
| `cas-multicharacter:client:logout` | Triggers client-side logout and returns to character select |

## Server Events

| Event | Description |
|-------|-------------|
| `cas-multicharacter:server:logout` | Logs out the player server-side and triggers client logout |
| `cas-multicharacter:LoadCharacter` | Loads a selected character |
| `cas-multicharacter:CreateNewChar` | Creates a new character with provided data |

## Usage Example — Triggering Character Select from Another Resource

```lua
-- Client-side
TriggerEvent("cas-multicharacter:LoadFromThirdParty")
```

## NUI Callbacks

| Callback | Direction | Description |
|----------|-----------|-------------|
| `onCharacterChange` | NUI -> Client | Player scrolls to a different character slot |
| `characterActions` | NUI -> Client | Player clicks Play or Delete on a character |
| `createNewChar` | NUI -> Client | Player submits new character creation form |
| `disconnect` | NUI -> Client | Player clicks disconnect button |
| `hideFrame` | NUI -> Client | NUI requests to hide itself |
| `mbl:checkTransactionIdIsAvailable` | NUI -> Client | Verifies a Tebex transaction ID |

## Server Callbacks

| Callback | Description |
|----------|-------------|
| `mbl:fetchCharacters` | Fetches all character data for a player (skin, clothes, job, metadata) |
| `mbl:server:DeleteChar` | Deletes a character and its skin data |
| `mbl:server:transactionCheck` | Validates and redeems a Tebex transaction ID |
| `rsg-multicharacter:server:getAppearance` | Returns skin/clothes data for a citizenid (used by rsg-appearance) |
