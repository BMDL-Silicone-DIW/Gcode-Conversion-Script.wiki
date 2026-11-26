# Parameter Clarification Home

This is the Home page for the parameter clarification part, which details on the command line parameters when using the Gcode conversion script.

The basic command structure is shown below (`` ` `` is used for **PowerShell** users, with **no trailing spaces** behind, and for Unix-style terminal users, please replace backticks with `\`):

<!-- Double backticks "``" is used to include backtick itself into the code block -->

```shell
# Please first navigate to the root of the repo directory!
uv run python -m gcode_conversion `
    --from $source_style --to $destination_style `
    $optional_parameters `
    "$input_filename" "$output_filename"
```

with each `$` field to be replaced by actual parameters. Later sections will detail on their acceptable values.

## Styles

The intended styles, for both `$source_style` and `$destination_style`, include:

- `cura`: **UltiMaker Cura slicer output**, which is typically Marlin-favored with **unmodified flow parameters**
- `marlin`: **Modified Marlin-style** Gcode, either by the MATLAB script or by the future refactored portion of this conversion script
- `klipper`: **Modified Klipper-style** Gcode

:hourglass: Right now, only the conversion path where **`$source_style` as `marlin` and `$destination_style` as `klipper`** is supported.

## Optional Parameters

Different conversion paths have their own optional parameters. Currently documented: [Marlin to Klipper](https://github.com/BMDL-Silicone-DIW/Gcode-Conversion-Script/wiki/Marlin-to-Klipper). The following diagram shows the implemented conversion direction:

```mermaid
graph LR

Cura[Cura slicer output]
Marlin[Modified Marlin-style]
Klipper[Modified Klipper-style]

Marlin --> Klipper
```

> :hourglass: We are still developing the script, so more paths and parameters will be included later.

## Filenames

Both `$input_filename` and `$output_filename` are filenames or paths. Relative paths are resolved against the current working directory, which is the repository root when following the command above. Quote paths containing spaces. The input and output must refer to different files.

:exclamation: The output directory **must already exist**. An existing output file is **replaced** after a successful conversion.

Each conversion writes to a temporary file in the output directory, whether or not the destination already exists. After conversion and writing succeed, the temporary file is closed and renamed to the destination, replacing an existing file. If conversion or writing fails, the temporary file is removed and an existing destination is left unchanged.
