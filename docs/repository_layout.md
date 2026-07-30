# Repository Layout

Use this repository for reusable helper software that should not live inside a
single robot application repository.

## Folders

```text
ros2/       ROS 2 packages
scripts/    Standalone shell or Python helper scripts
tools/      Native utilities, small command-line tools, and test programs
firmware/   Firmware projects or examples
docs/       Shared documentation
```

## Package Rules

- Keep each software item in its own folder.
- Include a local `README.md` for build, run, and wiring/setup notes.
- Keep generated files out of git unless they are intentionally shipped tools.
- Put udev rules, systemd units, or config examples inside the package folder.
- Prefer project-specific repositories for robot application code and this
  repository for reusable support software.
