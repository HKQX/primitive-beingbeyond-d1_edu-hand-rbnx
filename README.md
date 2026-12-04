# primitive-beingbeyond-d1_edu-hand-rbnx

*[中文版](./README_CN.md)*

`robonix.primitive.beingbeyond.d1_edu.hand` — Robonix primitive for the BeingBeyond
**D1 EDU** six-axis dexterous hand. Uses the **standard hand contracts** from the
Robonix source tree, plus two package-local extensions for joint state and tactile
reading. Talks to the DexHand SDK CAN link directly, with **no ROS backend**.

## Capabilities

| Contract | Transport | What it does |
|---|---|---|
| `robonix/primitive/hand/driver` | gRPC | lifecycle (`CMD_INIT` / `ACTIVATE` / `DEACTIVATE` / `SHUTDOWN`) |
| `robonix/primitive/hand/info` | gRPC | axis names and metadata |
| `robonix/primitive/hand/move_joint` | gRPC | axis-level position control, normalized `[0, 1]` |
| `robonix/primitive/hand/set_joint_speed_limits` | gRPC | per-axis speed ceilings, normalized `[0, 1]` |
| `robonix/primitive/hand/set_joint_torque_limits` | gRPC | per-axis torque ceilings, normalized `[0, 1]` |
| `robonix/primitive/hand/get_state` | gRPC | read the current axis positions (package-local IDL) |
| `robonix/primitive/hand/get_tactile` | gRPC | five-finger 40-cell tactile matrix (package-local IDL) |

The six axes are `thumb_cmc_pitch`, `thumb_cmc_yaw`, `index_mcp_pitch`,
`middle_mcp_pitch`, `ring_mcp_pitch`, `pinky_mcp_pitch`. Positions, speeds and
torque limits are **normalized `[0, 1]`**, not radians or newtons. `get_tactile`
returns the SDK's raw matrix (missing cells are `-1`); the readings are not forces
in newtons, and one contact reading does not prove a grasp.

## Configuration

Fields, units, defaults and failure conditions are in `config.spec`. The essentials:

- `hand_type` (`right` | `left`, default `right`) — selects the axis signs / mapping
  inside the DexHand SDK.
- `can_iface` (default `can0`) — the CAN interface the hand is wired to.
- `bring_can_up` (default `false`) — when true, init brings a DOWN interface up at
  `baudrate` (loading `can_driver` first if given). This needs root, `sudo -n`, or
  passwordless sudo rules for `ip link set … type can …` / `ip link set … up` /
  `modprobe <driver>`.
- `baudrate` (default `1000000`) — must match the hand controller firmware.
- `tactile_timeout_s` / `tactile_max_age_s` — freshness knobs for `get_tactile`
  (shared-lock wait and max data age; `ok` / `complete` / `fresh` are separate).

Every field also falls back to a matching `D1_HAND_*` env var.

## Dependencies and permissions

- Python **3.10** with `beingbeyond_d1_edu_sdk`, `robonix_api`, `numpy` and
  `grpcio` (pip: `pip install -r requirements.txt`; the SDK wheel is provided by the vendor).
- CAN permissions: see `bring_can_up` above; when not running as root, pre-configure
  the interface or install passwordless sudo rules.
- `scripts/start.sh` defaults to `$HOME/d1_edu_deploy/venv-py310/bin/python`;
  override with `D1_HAND_PYTHON` (and `RBNX_BIN` for the `rbnx` binary).

## Build and run

```bash
bash scripts/build.sh      # rbnx validate + codegen (gRPC stubs) + compile check
bash scripts/start.sh      # or let rbnx boot start it from a deployment manifest
rbnx caps -v | grep hand   # check all 7 capabilities registered and the provider is ACTIVE
```

`on_shutdown` stops hand output. There is no cleanup beyond that, so no
`scripts/stop.sh` is provided.

## Safety

- Commands are validated before dispatch: non-finite values, values outside
  normalized `[0, 1]` or unknown axis names are **rejected without action**
  (never clamped or truncated).
- Do the read-only checks first (`info` / `get_state`) before commanding
  `move_joint`.
- For the first close, lower the ceiling with `set_joint_torque_limits` to avoid
  pinching a finger or damaging the hand.
- A sent command is not an arrived position, and tactile contact is not a grasp —
  check `ok` / `complete` / `fresh` separately before trusting a reading.

## Layout

```
package_manifest.yaml   config.spec   pyproject.toml   README.md   README_CN.md
scripts/{build.sh, start.sh}
d1_hand/{__init__.py, main.py}
capabilities/{primitive/hand/*.toml, lib/hand/{srv/*.srv, msg/TactileMatrix.msg}}
```

## License

MulanPSL-2.0
