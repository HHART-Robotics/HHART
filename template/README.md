# HHART template

`hhart new NAME` copies this folder and renames `robot1` to NAME. The template runs without
hardware or ROS, and its ROS parts target ROS 2 Jazzy. Paths are relative to `software/`.

## Design

The template uses ports and adapters.

- The core, `python/src/robot1/core/`, holds the robot's logic and has no I/O or middleware.
- Ports are the protocols the core defines in `core/ports.py` and `hhart.ports`. The core reaches
  the outside only through them.
- Each adapter in `adapters/` connects one external system to a port and translates between them.
  Adapters hold no robot logic.
- The entry points in `apps/` construct the core and the adapters and wire them together.

ROS is one of the adapters, so other middleware can replace it without changing the core.

## What goes in the core

| Concern | Module |
| --- | --- |
| Command validation | `core/commands.py` |
| The command port: arbitration, operator latch, deadman timing | `core/session.py` |
| Every message that crosses the boundary | `core/contract.py` |
| Faults and staleness | `core/health.py` |
| Firmware wire format, as pure functions | `core/protocol.py` |
| ROS conventions (REP 103 units and frames), as pure functions | `core/ros_messages.py` |
| Port definitions | `core/ports.py` |

The core doesn't import `asyncio`, `socket`, `serial`, `websockets`, `rclpy`, `cv2` or `mcap`, and
doesn't read files, parse arguments or set up logging.

## Ports

These are the template's ports, as an example. A robot can add others, drop the ones it doesn't
need, or name them differently.

| Port | Implemented by | Called by |
| --- | --- | --- |
| `CommandPort` | `Session` (`core/session.py`) | `adapters/operator_server.py`, `adapters/ros/inputs.py`, `adapters/ros/node.py`, tests |
| `MotorSink` | `adapters/firmware_link.py`, `adapters/loopback.py`, `adapters/ros/devices.py` | `Session` |
| `TelemetrySource` | `adapters/firmware_link.py`, `adapters/loopback.py` | `Session` |
| `Publisher` | `hhart.websocket_publisher` | `Session` |
| `Clock` | `hhart.clock` | `Session` |
| `Capability` | `adapters/ros/node.py` (the ROS switch) | `Session` |

## Adapter rules

| Rule | Checked by |
| --- | --- |
| `core/` imports no I/O, transport or middleware library | `hhart check` |
| Imports point inward: `apps/` to `adapters/` to `core/`, never back | `hhart check` |
| Every entry point uses the core and has no effect on import | `hhart check` |
| `rclpy` and `rosidl_runtime_py` only in `adapters/ros/` | `hhart check` |
| No ROS import at module level | `hhart check` |
| Contract messages built only in `core/contract.py` | `hhart check` |
| Every command source goes through `CommandPort` | Review |
| One adapter per device, in the process that owns it. One publisher per actuator interface | Review |
| Adapters translate and hold no robot logic | Review |

`hhart check` runs the same checks as `python/tests/test_architecture.py`.

## Rules

| # | Rule | In this tree |
| --- | --- | --- |
| 1 | **Operators never see ROS.** Every operational function runs on the everyday systems the partner's staff already use, such as Windows, macOS, Android or iOS, without a terminal, and the operator never knows that ROS exists; any ROS stays on the robot or in an isolated environment, e.g. Docker or WSL. | `apps/web/` |
| 2 | **The core is the centre.** Logic resides in a core without input, output or ROS; ROS is an adapter, not the layer everything stems from. | `python/src/robot1/core/`, `apps/web/src/core/`, `apps/api/core/` |
| 3 | **One command path.** The operator, ROS and tests command through one port, behind which sit validation, arbitration and the deadman. | `core/ports.py`, `core/session.py`, `hhart.arbitration` |
| 4 | **Conventions in the core.** The ecosystem's conventions are pure functions in the core, tested without ROS; only the client library stays in its adapter. | `core/protocol.py`, `core/ros_messages.py` |
| 5 | **ROS by role.** ROS is placed by role: hardware integration inside the robot, where its drivers are used, and research access at its edge, on demand. | `ros/`, `adapters/ros/node.py` |
| 6 | **Contracts at the boundary.** Only contracts defined in the core cross the robot's boundary, and faults reach the operator in the contract's terms. | `core/contract.py`, `core/health.py`, `CONTRACT.md`, `adapters/operator_server.py`, `adapters/ros/passthrough.py`, `apps/web/src/core/`, `@hhart/ui` |
| 7 | **Device ownership.** An adapter runs in the process that owns the device it commands, and each actuator command interface has one publisher. | `adapters/firmware_link.py`, `adapters/ros/devices.py` |
| 8 | **Layered stop.** A host deadman covers every source, and a lowest tier stops the actuators whatever sent the last command, within derived bounds. | `core/session.py` (P and T; the host deadman is `hhart.arbitration`), `firmware/robot1/` (software and hardware watchdogs), `ros/robot1_bringup/config/controllers.yaml` |
| 9 | **Checked in the build.** Tests over the source fail the build when a rule breaks, and every program loads without ROS; firmware keeps its own rules. | `python/tests/test_architecture.py`, `python/tests/test_firmware.py`, `apps/web/architecture.test.ts`, `apps/api/architecture.test.ts`, `firmware/robot1/test/` |
| 10 | **Unattended deployment.** No engineer is needed: the robot starts at power-on and recovers from its own faults without anyone logging in, and ships with any middleware pinned. | `deploy/systemd/`, `ros/robot1.repos` |

## Layout

```text
software/
  CONTRACT.md               operator contract, generated by hhart contract
  python/                   robot package (pip or colcon)
    src/robot1/
      core/                 logic, no I/O or ROS. contract.py defines the contract
      adapters/             operator server, firmware link, loopback, ros/
      apps/                 entry points: bridge.py (embedded), robot.py (full ROS 2)
    tests/
  apps/                     deployable TypeScript apps
    web/                    operator UI, builds to dist/
    api/                    optional recordings API
  firmware/robot1/          PlatformIO project (embedded route)
  ros/                      colcon packages and robot1.repos (full ROS 2 route)
  deploy/systemd/           service units
.github/workflows/ci.yml
agentic-workflow/           optional instructions for coding agents, delete if unused
```

## Routes

There are two ways to reach the hardware. Everything above the device adapter is the same on both.

| | Embedded | Full ROS 2 |
| --- | --- | --- |
| Hardware via | `firmware/` | drivers and `ros2_control` in `ros/` |
| Entry point | `apps/bridge.py` | `apps/robot.py`, launched by `robot1_bringup` |
| Device adapter | `adapters/firmware_link.py` | `adapters/ros/devices.py` |
| ROS on the robot | Optional, off by default | Required |
| Last-resort stop | Firmware watchdog | Controller timeout, then firmware watchdog |
| Service | `robot1.service` | `robot1-ros.service` |
| Without hardware | `robot1-bridge --port loopback` | `mock_components` in `robot1.urdf` |

`hhart new NAME --route embedded` (or `ros`) keeps only one route. A robot with both switches
between them with:

```bash
sudo systemctl disable --now robot1 && sudo systemctl enable --now robot1-ros
```

## Contract

The contract is defined in `core/contract.py`.

| | Tier 1 | Tier 2 |
| --- | --- | --- |
| What | Commands, faults, state the UI depends on | Extra ROS topics, read-only |
| Declared with | `@CONTRACT.message` on a frozen dataclass | `CONTRACT.passthrough(...)` |
| Direction | Both | Robot to operator |
| Routes | Both | Full ROS 2 only |
| UI | Needs a view | Generic panel |

- `hhart contract` regenerates `CONTRACT.md` and the UI's golden fixture.
- The UI reads `describe` on connect and ignores unknown types, so adding messages or fields
  doesn't break it.
- Bump `CONTRACT.version` when a message or field is renamed or removed.
- After an operator stop, ROS and tests can't drive until the operator sends `release`.
- A device that keeps sending the same value is reported as stale.

## Run

```text
cd software/python
uv venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
uv pip install -e ".[dev]" "hhart==HHART_VERSION"
pytest
hhart check ../..
robot1-bridge --port loopback
```

UI, from the repo root:

```text
pnpm install
pnpm dev                                 # http://localhost:3000
pnpm test && pnpm typecheck
```

Firmware:

```text
cd software/firmware/robot1
uvx --from platformio pio test -e native
uvx --from platformio pio run -e teensy40 -t upload
```

On the robot, for the full ROS 2 route, with the repo cloned to `~/ws/src/robot1`:

```bash
cd ~/ws
vcs import src < src/robot1/software/ros/robot1.repos
rosdep install --from-paths src --ignore-src -y
colcon build && source install/setup.bash
ros2 launch robot1_bringup robot1.launch.py
```

- On the embedded route, `deploy/systemd/robot1.service` has the venv setup.
- `robot1-web.service` serves the UI on port 8080.
- Tier 2 tests (`tests/ros/`) need ROS 2 Jazzy sourced.
- Motors stay off until `firmware/robot1/src/hw_watchdog.cpp` is implemented for the board.

## Adapting

1. Declare the robot's messages in `core/contract.py`, then run `hhart contract`.
2. Measure `MAX_MPS` and `TRACK_M` on the robot, set them in `core/ros_messages.py`, and use the
   same values in `controllers.yaml` and `robot1.urdf`.
3. Set `DEADMAN_PERIOD_S` and `DEADMAN_TIMEOUT_S` in `core/session.py` so that together they fit
   inside the robot's stop bound.
4. Connect the hardware. On the embedded route, that's `adapters/firmware_link.py`, `applyMotors`
   in `firmware/robot1/src/main.cpp` and the watchdog in `src/hw_watchdog.cpp`. On the full ROS 2
   route, add the drivers to `ros/robot1.repos`, wire them up in `adapters/ros/devices.py`, and
   replace `mock_components` in `robot1.urdf` with the robot's hardware interface.
5. Put the 3D model in `apps/web/src/robot/scene.ts` and other views in `apps/web/src/`.
6. Set the user, paths and serial port in `deploy/systemd/`.
7. Prefer standard ROS messages. Custom ones go in a `robot1_interfaces` package.

## Licence

Files from the HHART template are licensed under Apache-2.0
(`LICENSES/Apache-2.0.txt`), Copyright 2026 Jackson Russell and the HHART
contributors, and may have been modified. Add the robot's own licence as `LICENSE` at
the root.
