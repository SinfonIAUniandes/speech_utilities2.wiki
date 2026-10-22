# Logging

## Why there is a bridge

Modules under `logic/` use the standard library `logging` module rather than
the ROS logger. That keeps them importable and testable without ROS, which is
the same reason they do not import `rclpy` and do not locate their own files.

The cost is that their records would go to stdout, where ROS cannot see them:
no severity, no timestamp, nothing on `/rosout`, nothing in recorded logs. The
bridge closes that gap.

## Using it

A node installs it once, in its constructor:

```python
from .logic.log_bridge import install as install_log_bridge

install_log_bridge(self.get_logger())
```

From then on every record from any module under `speech_utilities2` is
re-emitted through that node's ROS logger at the matching severity.

| Function or class | Purpose |
| --- | --- |
| `install(ros_logger, level=logging.DEBUG)` | Route package logs to a ROS logger |
| `RosLogHandler` | The handler doing the forwarding |
| `PACKAGE_LOGGER` | Root logger name, `speech_utilities2` |

Calling `install` twice replaces the handler rather than adding a second one,
so two nodes in one process do not duplicate every line.

## Verbose output

Full prompt and conversation dumps sit at debug level and are hidden during
normal operation. Nothing prints the robot's persona or what the person said
unless you ask for it:

```bash
ros2 run speech_utilities2 conversation_node --ros-args --log-level debug
```

The default forwards everything to ROS and lets the ROS logger decide, so
verbosity is controlled in one place rather than two.

## What changed and why

Logging in the LLM handler goes through this bridge rather than `print`, so
it carries a severity and reaches `/rosout`. The two records that would
otherwise carry content, the settings dump and the conversation dump, are
summaries at info level with the full content at debug. Nothing logs the
persona or what the person said at the default level.
