# Installation

## Dependencies

| Resource | Required |
|----------|----------|
| `rsg-core` | Yes |
| `rsg-appearance` | Yes |
| `rsg-spawn` | Yes |
| `weathersync` | Yes |
| `oxmysql` / `ghmattimysql` / `mysql-async` | One of these |

## Setup

1. Place `cas-multicharacter` in your server's `resources` folder
2. Add `ensure cas-multicharacter` to your `server.cfg` (after `rsg-core` and `rsg-appearance`)
3. Import the SQL file:

```sql
-- Run tebexintegratersg.sql in your database
-- This creates the required tables: cas_slots, cas_multichartebexids
```

4. If replacing the default `rsg-multicharacter`, ensure it is stopped:

```cfg
# server.cfg
#ensure rsg-multicharacter
ensure cas-multicharacter
```
