# Tebex Slot Unlock System

The resource includes a Tebex integration for selling additional character slots.

## How It Works

1. Admin creates a transaction ID via RCON/console:

```
purchaseslot <tebex_transaction_id>
```

2. Player enters the transaction ID in the NUI to unlock a locked slot
3. The system verifies the ID hasn't been used, marks it as used, and unlocks the slot for that player's license

## Database Tables

```sql
-- Stores Tebex transaction IDs
CREATE TABLE IF NOT EXISTS `cas_multichartebexids` (
    `id` INT AUTO_INCREMENT PRIMARY KEY,
    `tebexId` VARCHAR(255) NOT NULL,
    `used` TINYINT(1) DEFAULT 0
);

-- Stores which slots each player has unlocked
CREATE TABLE IF NOT EXISTS `cas_slots` (
    `id` INT AUTO_INCREMENT PRIMARY KEY,
    `license` VARCHAR(255) NOT NULL,
    `unlockedSlots` LONGTEXT DEFAULT '[]'
);
```
