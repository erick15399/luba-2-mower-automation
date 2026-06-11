# Luba 2 Mower Automation

Automation tools and scripts for Mammotion Luba 2 robotic mowers, focused on improving rain-handling behavior.

## Problem

The Luba 2's built-in rain sensor causes the mower to return to the dock and **abandon** the current scheduled task when rain is detected. Unlike a true pause/resume, the task is discarded, requiring manual intervention to restart mowing even after the rain stops and grass dries.

## Goal

Provide reliable automatic restart of mowing schedules after rain stops, with configurable delays and weather-aware logic.

## Approach

This project uses [Home Assistant](https://www.home-assistant.io/) + the [Mammotion Home Assistant integration](https://github.com/mikey0000/Mammotion-HA) to take full control of scheduling and rain-delay logic.

### Key Features (Planned)

- Monitor local weather / rain sensors
- Configurable "after-rain" delay before resuming
- Automatic retry until conditions are suitable
- Full schedule management outside the native Mammotion app
- Notifications for rain events and resume actions

## Related Resources

- [Mammotion-HA Integration](https://github.com/mikey0000/Mammotion-HA)
- [luba-mower-scheduler Example](https://github.com/shawwellpete/luba-mower-scheduler)
- [PyMammotion Python Library](https://github.com/mikey0000/PyMammotion)

## Status

🚧 Project initialized — automation design in progress.

## License

MIT (or your preferred license)
