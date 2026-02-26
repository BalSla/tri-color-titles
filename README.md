
# TriColor Title (DaVinci Resolve)

TriColor is a custom Fusion Title preset that renders three stacked text lines over three colored stripes (flag style). It is designed as a single Title you can drop on the Edit page and customize in the Inspector.

## What it does

- Three text lines: Upper, Central, Bottom.
- Three matching stripes behind the text.
- Shared font + size (global), plus per-line text and color controls.
- 3D displacement + lighting for a subtle animated surface (built into the preset).

## Controls (Inspector)

Global
- Font / Style / Size (shared by all three lines).

Upper text
- Text value
- Text color
- Color Type

The same settings for Central & Bottom texts
![TextSet.png](TextSet.png)

Flag colors
- Upper stripe color
- Central stripe color
- Bottom stripe color
![StripesSet.png](StripesSet.png)

Note: The control names may appear as labels like "Upper text", "Central text", "Bottom text", and "Flag Colors" in the Inspector.

## Install (macOS)

1. Close DaVinci Resolve.
2. Copy `TriColor.setting` into:
	`~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Templates/Edit/Titles/`
3. Launch DaVinci Resolve.
4. Go to Edit page -> Effects -> Titles. The preset should appear as "TriColor".

## Install (Windows)

1. Close DaVinci Resolve.
2. Copy `TriColor.setting` into:
	`%APPDATA%\Blackmagic Design\DaVinci Resolve\Fusion\Templates\Edit\Titles\`
3. Launch DaVinci Resolve.
4. Go to Edit page -> Effects -> Titles. The preset should appear as "TriColor".

## Usage

1. Drag the TriColor title onto the timeline.
2. Select the title clip and open the Inspector.
3. Set the three text lines and stripe colors.
4. Adjust font and size as needed.

## Troubleshooting

- Title not showing: confirm the file name is `TriColor.setting` and the path is correct.
- Still missing: restart Resolve and re-open the project.
- Custom fonts: install the font at OS level and restart Resolve.

## Credits

This preset was built using techniques from:
- [Grouping Parameters and Creating Custom Pages in Fusion](https://www.youtube.com/watch?v=fagNxubikrg) - Guide on organizing parameters in Fusion presets.