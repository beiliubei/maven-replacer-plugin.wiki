### Usage Guide
***
#### Parameters used in any execution
| Parameter | Required | Default | Description
|---|---|---|---|
| `phase` | no | compile | The desired phase can easily be redefined here. Typically used phases are: compile, test and prepare-package. |
| `goal` | yes |  | Always "replace".  |
| `outputDir` | no |  | Destination directory relative to `baseDir` for all replaced files to be written to. |
| `outputBasedir` | no |  | Destination directory relative to the execution directory for all replaced files to be written to. Use with `outputDir` to have files written to a specific base location. |
| `basedir` | no |  | Path to base relative files for replacements from. This feature is useful for multi-module projects. |
|  `preserveDir` | no | true | Preserve the directory structure of files found with the includes parameter when writing to the outputDir. |
| `quiet` | no | false | Stops printing a summary of files that have had replacements performed upon them when true. |
| `ignoreErrors` | no | false | Ignore any errors with missing files or any other exceptions caused by this plugin. The Maven build will continue and log an error if `ignoreErrors` is set to true and an error occurs. |
| `maxReplacements` | no |  | Maximum number of files allowed for replacements. |