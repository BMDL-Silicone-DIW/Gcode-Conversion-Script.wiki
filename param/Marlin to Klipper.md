# Marlin $\rightarrow$ Klipper Path

This page explains the optional parameters specifically for the Marlin-to-Klipper conversion path.

## `--silicone-only`

`--silicone-only` enables the **fixed 1:1 silicone profile**, including the coordinate placement described below. For the commands currently handled, it:

- Removes plastic `E` parameters from movement commands and plastic E-only `G92` resets, while retaining travel and feedrate updates.
- Consumes `M163`, `M164`, and virtual-tool selections after validating the mix and tool settings.
- Drops `M106`, `M107`, `M109`, `M140`, and `M190`. For `M104`, only an explicit `S0` heater-off command is retained.

For the Marlin system, `M163` stages channel weights; `M164` commits them to a virtual tool. Accepted silicone mixes have equal positive weights on channels 0 and 1 and zero on channel 2. Plastic mixes have zero on channels 0 and 1 and a positive weight on channel 2. Other mixes raise an error.

Without this flag, silicone-specific filtering and placement are disabled, and thermal/fan commands pass through. However, `M163`, `M164`, and tool selections **raise an error** because mixed-material conversion is not implemented. General translations, including `G4 S`, parameterless `G29`, and supported `M205 X/Y` forms, apply with or without the flag; motion settings are therefore not all preserved unchanged.

A typical command block for silicone only workflow is shown below:

```shell
# Please first navigate to the root of the repo directory!
uv run python -m gcode_conversion --from marlin --to klipper --silicone-only "input.gcode" "output.gcode"
# Do not forget to replace the filename placeholders with the actual paths!
```

### Coordinate Mapping for Klipper

With software endstops enabled and the relevant axes homed, the project's legacy Marlin firmware clamps movement targets to its configured boundaries. Klipper's CoreXY implementation rejects movements outside its configured travel limits. See [Marlin 2.0.9.1 motion limits](https://github.com/MarlinFirmware/Marlin/blob/2.0.9.1/Marlin/src/module/motion.cpp#L727-L775) and [Klipper CoreXY limit checks](https://github.com/Klipper3d/klipper/blob/master/klippy/kinematics/corexy.py#L61-L80). The different travel ranges in this project come from the two printer configurations, rather than an inherent difference in available travel between the firmware packages.

The converter's placement rules check X/Y values against **$-35 \leq X \leq 245$ and $-30 \leq Y \leq 255$**, in mm. These bounds are currently **constants in the converter** rather than settings loaded from `printer.cfg`. **Relative X/Y moves, X/Y coordinate resets, bare `G92`, arcs, and inch units** currently raise errors; relative Z moves remain supported. Entering a different transformed placement requires an absolute move specifying both X and Y. Z is neither transformed nor range-checked by these placement rules.

The current `--silicone-only` placement profile also assumes the single-material
workflow used by the January 2026 insole files. Defined silicone **`T5`**, intended for **normal silicone printing**, uses

$$
\begin{cases}
    X_{new} = X_{old} - 15 \\
    Y_{new} = Y_{old}
\end{cases}
$$

Defined silicone **`T6`**, intended for **preparation and parking**, uses

$$
\begin{cases}
    X_{new} = Y_{old} \\
    Y_{new} = 165 - X_{old}
\end{cases}
$$

**Plastic travel** retains its **source coordinates**. Travel under an **undefined tool** is
**clamped to the X/Y carriage limits**; a movement containing `E` under an **undefined tool** raises an **error**. A tool is defined only after its mix has been committed with `M164`, not merely selected with `T`.

**The comment `;TYPE:SILICONE-START`** also selects **placement used for preparation** for **the
approach that precedes `T6`**, *even while plastic `T4` is still selected*. Selecting `T5`
ends this approach override. This preserves the position of the following stationary
silicone purge. `LAYER_COUNT` is not used to select placement. Interleaved material workflows are not
supported by this placement profile.

#### :computer: Notes for Developers

Python callers can pass `print_transform` (transformation rule for normal printing) and `preparation_transform` (transformation rule for the preparation stage) instances of
`gcode_conversion.coordinates.XYTransform` to `convert_records` to adjust placement.
