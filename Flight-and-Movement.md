**English** | [简体中文](飞行与移动)

# Flight and Movement

## Flight permission

Server operators can toggle their own flight with `/kt flight on|off|toggle`. Addon mods can also grant flight through the API (for example from equipment or skills). With flight permission you can fly in survival like in creative.

- **Shift + F** toggles flight inertia.
- **Left Shift** is the speed modifier.
- In creative, **Alt + K** toggles noclip: you pass through blocks and keep your standing eye height.

Entering creative mode shows flight speed and noclip tips. Click **[Click to dismiss tips]** at the end of the message to stop receiving these tutorials in this world. This is a personal preference: it survives respawning and rejoining, and does not affect other players or other worlds. You can also run `/kt flight tips off` without operator permissions.

## Superman flight

When you have the Superman-flight ability:

| Input | Action |
|---|---|
| Double-tap Space | Start/stop Superman flight (takes priority over vanilla creative double-tap flight) |
| Single Space | Leave the horizontal pose during fast horizontal flight, without stopping Superman flight |
| W / S | Forward / back |
| A / D | Roll, not strafe |
| Shift | Smooth acceleration, no sneaking |
| Ctrl + W | Reach the current target top speed at once |
| Shift + mouse wheel | Change the target top speed, up to 100x; the value is remembered |
| Alt | Free look |

The mouse only moves the camera. The field of view follows your actual speed smoothly. During horizontal flight the player uses a low, real hitbox, which is restored on respawn, dimension change or rejoining.

## Crawling

Press **C** to start or stop crawling, which lets you pass one-block-high gaps. You cannot start crawling during horizontal Superman flight.

## Mining mode

**Alt + H** switches between single and continuous mining.
