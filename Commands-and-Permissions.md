# Commands and Permissions

## Admin Commands
| Command | Permission | Description |
|---------|------------|-------------|
| `/zeta reload` | `zeta.admin.reload` | Reload configuration |
| `/zeta spawn <type>` | `zeta.admin.spawn` | Spawn custom zombie |
| `/zeta debug` | `zeta.admin.debug` | Toggle debug mode |

## Permission Structure
```yaml
permissions:
  zeta.admin.*:
    description: Access to all ZETA-Hordes commands
    children:
      zeta.admin.reload: true
      zeta.admin.spawn: true
      zeta.admin.debug: true
```