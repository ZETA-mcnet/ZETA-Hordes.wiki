# Configuration Guide

## config.yml
```yaml
# Core Settings
world-whitelist:
  - "world"
  - "world_nether"

# Horde Settings
zombie-count:
  min: 10
  max: 20

spread:
  min-distance: 20
  max-distance: 40

hordes:
  follow-range: 256.0

# AFK Settings
afk:
  timeout: 300
  track:
    movement: true
    rotation: true
    actions: true
    chat: true
    inventory: true
  movement-threshold: 0.2
  rotation-threshold: 15.0

# Zombie Types
horde-composition:
  guaranteed-special: true
  max-special-percentage: 30.0
  scaling:
    enabled: true
    factor: 0.1
    max-multiplier: 2.0
```

## Configuration Sections Explained

### World Whitelist
Controls which worlds hordes can spawn in. Only listed worlds will have horde events.

### Horde Settings
Configures the size and spread of hordes:
- `zombie-count`: Minimum and maximum zombies per horde
- `spread`: How far from players zombies can spawn
- `follow-range`: How far zombies can track players (set to -1 for unlimited)

### AFK Settings
Controls the anti-AFK system:
- `timeout`: Seconds before considering a player AFK
- `track`: What actions to monitor
- `thresholds`: Minimum movement/rotation to count as activity