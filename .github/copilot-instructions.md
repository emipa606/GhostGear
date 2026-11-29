# GitHub Copilot Instructions for Ghost Gear (Continued)

Welcome to the Ghost Gear (Continued) mod! This mod brings you ultra-tech shielded armor with unique "ghosting" capabilities, defensive proximity bursts, caltrops pods, grappling hooks, and high-tech rail weapons using neurotoxins and shuriken ammunition. It also includes haywire tech that is effective against mechanoids. Ghost Gear is provided as an expansion mod for RimPlas, making use of the advanced material options provided.

## Key Features and Systems

### Armor and Weapons
- **Ghosting Capabilities**: Armor that allows the wearer to become invisible.
- **Defensive Proximity Burst**: A defensive mechanism that creates an explosion when enemies get too close.
- **Caltrops Pods**: Pods that deploy caltrops to hinder enemy movement.
- **Grappling Hook**: A tool that allows the wearer to grapple and move around.
- **High-Tech Rail Weapons**: Weapons that use neurotoxins and shuriken ammunition.

### Haywire Tech
- Effective against mechanoids.

### Compatibility
- Compatible with various other mods such as Camouflage and Stealth, Diseases Overhauled, Industrialisation, Medical Supplements, Rimatomics, Tactical Charge Gear, Utility Supplements, and VFE - Production.

### Multiplayer Support
- Native support for multiplayer.

## Coding Patterns and Conventions

- **Modular Design**: The mod is designed in a modular manner, allowing for easy extension and maintenance.
- **Harmony Patching**: Utilizes Harmony patching for hooking into existing game code without modifying it.
- **XML Integration**: Heavy use of XML files for defining game elements such as armor, weapons, research projects, and other in-game items.

## XML Integration

- **Def Files**: XML files are used to define game elements such as armor, weapons, research projects, and other in-game items. These files are located in the `Defs` directory.
- **Example Def File**: `Defs_Natural_lead.xml` defines natural lead resources, while `Defs_GhostGearFab.xml` defines the Ghost Gear fabrication bench.

## Harmony Patching

- **Postfix Patches**: Commonly used to add functionality to existing methods without modifying them directly.
- **Prefix Patches**: Used when you need to modify the input parameters or perform actions before the original method is executed.
- **Example Patch**: `Apparel_CheckPreAbsorbDamage.cs` contains a postfix patch for the `CheckPreAbsorbDamage` method in the `Apparel` class.

## Suggestions for Copilot

- **Generate XML Definitions**: Help generate XML files for new armor, weapons, or other in-game items.
- **Harmony Patches**: Assist in creating Harmony patches for hooking into existing game methods.
- **Modular Code**: Suggest best practices for writing modular and maintainable code.
- **Compatibility Checks**: Help ensure compatibility with other mods by identifying potential conflicts and suggesting solutions.

## Contributing

- **Reporting Issues**: Please report issues using the Discord channel for error reporting.
- **Submitting Solutions**: If you have a solution for a problem, please post it to the GitHub repository.
- **Mod Sorting**: Use RimSort to sort your mods for better compatibility and performance.

## Credits

- **Oskar Potocki**: Power armor and weaponry artwork.
- **Mod Author**: pelador

## License

- **CC BY-NC-SA 4.0**: This mod is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.

We hope you enjoy using Ghost Gear (Continued) and that GitHub Copilot helps you with your modding endeavors!

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

