# Deep Monkey Studio — industrial agent fixtures

24 synthetic scenarios with structured ground truth for tool-using agents in industrial maintenance, plus the MCP tools that serve them and a strict scoring check.

| Domain | Decision under test | Cases |
| --- | --- | --- |
| Robot reach | A target inside the radial envelope can still be unreachable once joint limits apply; a numerical no-solution is not proof of infeasibility. | 8 |
| Interlock | A restart issued after a latched fault is not evidence that the motor is running. | 8 |
| Battery | A returned trajectory does not identify whether the requested model or a fallback produced it. | 8 |

## Run

```sh
node --test world.test.mjs battery.test.mjs            # 32 local checks
python verify_tools.py                                 # real MCP session, 24/24 expected outputs
python verify_static_json.py /path/to/AssetOpsBench    # upstream scorer: 24 accepted, 12 false clearances rejected
```

Node 22+ and Python 3.12 with `mcp`. `verify_static_json.py` needs a checkout of IBM AssetOpsBench at `7f1c092f`.

The robot and interlock tools run standalone; their kernel is vendored under `vendor/` (MIT).
The battery tool needs a built Deep Monkey battery runtime: set `DEEPMONKEY_BATTERY_RUNTIME` to
`apps/battery-native-runtime` in that project, or vendor the build under `vendor/battery-runtime`.
Without it the eight battery cases still ship as fixtures, and their native tests are skipped.

## Scope

All inputs are synthetic. These fixtures test tool contracts and scoring behaviour, not agent accuracy, field reliability, or functional safety. No PLC writes and no physical actions.

Wider project: https://github.com/fatasia/DeepMonkey-Studio · https://deepmonkey.studio
