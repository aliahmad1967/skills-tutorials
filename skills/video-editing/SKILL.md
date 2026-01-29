---
name: video-editing
description: Use the video-cli tool for quick command-line video editing operations like trimming, resizing, converting to GIF, and more
---

# Video Editing with video-cli

This skill teaches you how to use the `video-cli` tool, a command-line utility for quick video editing operations. The tool provides simple one-line commands for common video editing tasks.

## When to use

Use this skill when the user needs to:

- Edit videos from the command line
- Convert videos to GIFs
- Trim, resize, or crop videos
- Change video playback speed (retime)
- Extract frames from videos
- Tile multiple videos together
- Convert image sequences to videos
- Perform quick video format conversions

## Installation

Before using video-cli commands, check if the tool is installed. If not, install it using `uv tool install`:

```bash
# Check if video-cli is installed
video-retime --help

# If not installed, install using uv tool
uv tool install video-cli
```

**Note**: `video-cli` is a Python package that can be installed via pip or uv tool. The `uv tool install` method is preferred as it isolates the tool in its own environment.

## Available Commands

### video-retime: Video Retiming (Speed Up/Down)

Change the playback speed of a video.

```bash
# Speed up video by 2x
video-retime input.mp4 --retime 2

# Speed up and overwrite original file
video-retime input.mp4 --retime 2 --inplace

# Slow down video (0.5x speed)
video-retime input.mp4 --retime 0.5
```

### video-togif: Create a GIF

Convert a video to an animated GIF.

```bash
# Create GIF with 2 fps for 5 seconds
video-togif input.mp4 --fps 2 --duration 5

# Create GIF with resize (50% of original)
video-togif input.mp4 --fps 2 --duration 5 --resize 0.5

# Show help for more options
video-togif --help
```

### video-trim: Video Trimming

Extract a portion of a video.

```bash
# Trim video starting at 3 seconds for 5 seconds duration
video-trim input.mp4 --start 3 --duration 5

# Trim from start to specific duration
video-trim input.mp4 --duration 10

# Show help for more options
video-trim --help
```

### video-resize: Video Resizing

Resize a video to a different resolution.

```bash
# Resize to 50% of original size
video-resize input.mp4 --scale 0.5

# Resize to 200% (enlarge)
video-resize input.mp4 --scale 2.0

# Show help for more options
video-resize --help
```

### video-crop: Crop a Region

Crop a specific region of a video (interactive).

```bash
# Interactive crop (opens GUI to select region)
video-crop input.mp4

# Show help for more options
video-crop --help
```

### video-toimg: Convert Video to Images

Extract frames from a video as image files.

```bash
# Extract every 10th frame, starting at 3s for 10s duration
video-toimg input.mp4 --per 10 --start 3 --duration 10

# Extract all frames
video-toimg input.mp4

# Show help for more options
video-toimg --help
```

### video-fromimg: Create Video from Images

Create a video from a sequence of images.

```bash
# Create video from images at 30 fps
video-fromimg --input-files "frames/*.jpg" --fps 30 output.mp4

# Show help for more options
video-fromimg --help
```

### video-tile: Video Tiling

Combine multiple videos into a tiled layout.

```bash
# Tile two videos side by side (1 row, 2 columns)
video-tile video1.mp4 video2.mp4 --shape 1x2 -o tiled_output.mp4

# Tile four videos in 2x2 grid
video-tile video1.mp4 video2.mp4 video3.mp4 video4.mp4 --shape 2x2 -o tiled_output.mp4

# Show help for more options
video-tile --help
```

### video-tovideo: Convert to Video

Convert a video to a different format or codec.

```bash
# Convert video format
video-tovideo input.mp4

# Show help for more options
video-tovideo --help
```

## Usage Workflow

When a user requests video editing:

1. **Check if video-cli is installed**: Run a simple command like `video-retime --help` to verify installation
2. **Install if needed**: Use `uv tool install video-cli` if the tool is not found
3. **Identify the appropriate command**: Based on the user's request, select the right video-cli command
4. **Run the command**: Execute the command with appropriate parameters
5. **Verify output**: Check that the output file was created successfully

## Common Patterns

### Quick GIF creation from video

```bash
# Install if needed
uv tool install video-cli

# Create a 5-second GIF at 10 fps, resized to 50%
video-togif input.mp4 --fps 10 --duration 5 --resize 0.5
```

### Trim and resize workflow

```bash
# First trim the video
video-trim input.mp4 --start 10 --duration 30 -o trimmed.mp4

# Then resize the trimmed video
video-resize trimmed.mp4 --scale 0.5 -o final.mp4
```

### Extract frames and recreate video

```bash
# Extract frames
video-toimg input.mp4 -o frames/

# Process frames (user can edit them)
# ...

# Recreate video from frames
video-fromimg --input-files "frames/*.jpg" --fps 30 output.mp4
```

## Tips

- Always use `--help` with any command to see all available options
- Most commands support `-o` or `--output` to specify output filename
- Use `--inplace` carefully as it overwrites the original file
- For GIF creation, lower fps values create smaller files
- The `--resize` parameter accepts decimal values (e.g., 0.5 for 50%, 2.0 for 200%)
- When using glob patterns for images, wrap them in quotes: `"frames/*.jpg"`

## Error Handling

If you encounter errors:

1. **Command not found**: Install video-cli using `uv tool install video-cli`
2. **File not found**: Verify the input file path is correct
3. **Permission errors**: Check file permissions or try a different output location
4. **Format errors**: Ensure the input file is a valid video format
5. **Missing dependencies**: video-cli requires ffmpeg; ensure it's installed on the system

## Repository

Source: [wkentaro/video-cli](https://github.com/wkentaro/video-cli)
