# Missing Modules

In this section are listed modules from the standard Rust libraries which result unusable for various reasons.

## `std::process`

The `std::process` module is unsupported in its entirety. Due to how the system works, userland applications are completely incapable of spawning or managing processes. In Horizon OS, the concept of parent/child processes doesn’t exist, and all processes (which mainly address system-specific functionality) are all managed directly by the firmware.
However, `std::env` (and environmental variables in general) are functional for compatibility purposes. Beware of external crates and libraries which require access to processes.

# Structural Differences

In this section are listed quirks of the 3DS systems which cause abnormal behaviour in standard use cases. Some of these may completely change the way you should look at development on this system, even though APIs may be left unchanged.

## Cooperative threading and `std::thread`

