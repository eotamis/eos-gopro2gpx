# CLAUDE.md - AI Assistant Guide for gopro2gpx

## Project Overview

**gopro2gpx** is a Python tool that extracts GPS metadata from GoPro video files (MP4) and converts it to standard GPS formats (GPX, KML, CSV). It parses GoPro's proprietary GPMF (GoPro Metadata Format) data stream using FFmpeg.

- **Version**: 0.3
- **License**: GNU GPL v3
- **Author**: Juan M. Casillas
- **Repository**: https://github.com/juanmcasillas/gopro2gpx

### Supported Devices
- GoPro Hero 5, 6, 7, 8, 9, 11, 13
- GoPro Fusion
- GoPro MAX
- Karma Drone

## Directory Structure

```
eos-gopro2gpx/
├── gopro2gpx/              # Main Python package
│   ├── __init__.py         # Version definition (VERSION = "0.3")
│   ├── __main__.py         # Entry point (calls main())
│   ├── gopro2gpx.py        # Main application logic
│   ├── config.py           # Configuration management
│   ├── ffmpegtools.py      # FFmpeg/FFprobe wrapper
│   ├── fourCC.py           # GPMF fourCC label parsers
│   ├── gpmf.py             # GPMF stream parser
│   ├── gpshelper.py        # GPS data structures & output generators
│   └── klvdata.py          # KLV (Key-Length-Value) data parser
├── test/
│   └── test_samples.py     # Pytest test suite
├── samples/                # Binary test data & expected outputs
│   ├── *.bin               # Raw GPMF binary samples
│   ├── *.gpx               # Expected GPX outputs
│   ├── *.kml               # Expected KML outputs
│   └── *.csv               # Expected CSV outputs
├── doc/                    # Documentation images
├── gopro2gpx_gui_ENG.py    # English GUI (Tkinter)
├── gopro2gpx_gui_SPA.py    # Spanish GUI (Tkinter)
├── setup.py                # Package installation script
├── instalador.spec         # PyInstaller spec for Windows
└── README.md               # User documentation
```

## Core Modules

### gopro2gpx.py (Main Application)
- Entry point: `main()` -> `main_core(args)`
- `BuildGPSPoints(data, skip, skipDop, dopLimit, timeShift)` - Processes parsed GPMF data into GPS points
- `parseArgs()` - CLI argument parsing
- Handles GPS5 (older cameras) and GPS9 (Hero 11+) data formats

### ffmpegtools.py (FFmpeg Integration)
- `FFMpegTools` class wraps ffmpeg/ffprobe commands
- `getMetadataTrack(fname)` - Finds GPMF stream in MP4
- `getMetadata(track, fname)` - Extracts raw binary metadata
- Supports both JSON (v4+) and text output parsing

### fourCC.py (GPMF Label Parsers)
- Defines data structures: `GPSData`, `GPS9Data`, `XYZData`, `SYSTData`, etc.
- Label classes for each fourCC type (e.g., `LabelGPS5`, `LabelGPS9`, `LabelGPSF`)
- `labels` dict maps fourCC strings to parser classes
- `Manage(klvdata)` - Main dispatch function for parsing

### gpmf.py (Stream Parser)
- `GpmfFileReader` - Reads telemetry from MP4 or binary files
- `parseStream(data_raw, verbose)` - Converts raw bytes to KLV objects

### gpshelper.py (Output Generation)
- `GPSPoint` class - GPS data point representation
- `generate_GPX(points, start_time, trk_name)` - Creates GPX 1.1 XML
- `generate_KML(gps_points)` - Creates KML for Google Earth
- `generate_CSV(points, start_time, trk_name)` - Creates CSV for DashWare
- `_prioritize_gps9(points)` - Filters GPS9 points when both GPS5 and GPS9 exist

### config.py (Configuration)
- `Config` class manages ffmpeg/ffprobe paths
- `setup_environment(args)` - Initializes configuration
- Config file locations:
  - Windows: `%APPDATA%\gopro2gpx\gopro2gpx.conf`
  - Unix: `$HOME/.config/gopro2gpx.conf`

## Key Data Structures

### GPS Data Named Tuples (fourCC.py)
```python
GPSData = namedtuple("GPSData", "lat lon alt speed speed3d")
GPS9Data = namedtuple("GPS9Data", "lat lon alt speed speed3d days_since_2000 secs_since_midnight dop fix")
XYZData = namedtuple('XYZData', "y x z")
SYSTData = namedtuple("SYSTData", "seconds miliseconds")
```

### GPSPoint Class (gpshelper.py)
```python
class GPSPoint:
    latitude, longitude, elevation, time, speed
    hr, cad, cadence, temperature, atemp, power, distance
    name  # 'GPS5' or 'GPS9'
```

## Development Workflow

### Installation
```bash
# From repository
python -m pip install .

# Or direct from git
pip install git+https://github.com/juanmcasillas/gopro2gpx
```

### Running the Tool
```bash
# Basic usage
gopro2gpx input.mp4 output

# With options
gopro2gpx -s -vvv input.mp4 output  # Skip bad points, verbose

# From binary dump
gopro2gpx -b samples/hero07.bin output

# Module execution
python -m gopro2gpx input.mp4 output
```

### CLI Arguments
- `files` - Input MP4 or binary files (multiple allowed)
- `outputfile` - Output prefix (generates .gpx, .kml, .csv)
- `-v/-vv/-vvv` - Verbosity levels
- `-b/--binary` - Read from binary dump instead of MP4
- `-s/--skip` - Skip bad GPS points (GPSFIX=0)
- `--skip-dop` - Skip high DOP points
- `--dop-limit N` - DOP threshold (default: 2000)
- `--time-shift N` - Shift timestamps by N seconds
- `--gpx/--kml/--csv` - Generate only specific format

### Testing
```bash
# Run all tests
pytest

# Run specific test
pytest test/test_samples.py

# Test with verbose output
pytest -v
```

Tests use binary samples in `samples/` directory and compare output against expected files.

## Dependencies

### External
- **FFmpeg** - Video processing (must be in PATH or configured)
- **FFprobe** - Stream analysis

### Python
- Python 3.x
- Standard library only (no external packages required)
- pytest (for testing)

## Coding Conventions

### Language
- Code comments mix Spanish and English (Spanish for GUI/config, English for core logic)
- Function/variable names in English

### Style
- Classes use PascalCase
- Functions use snake_case
- Constants use UPPER_CASE
- Tab indentation in some files, spaces in others (inconsistent)

### Error Handling
- Print warnings for skipped/bad data points
- `FileNotFoundError` for missing files
- Generic `Exception` for missing metadata

### FourCC Label Pattern
```python
class LabelXXXX(LabelBase):
    def __init__(self):
        LabelBase.__init__(self)

    def Build(self, klvdata):
        # Parse klvdata.rawdata and return structured data
        pass
```

## Common Tasks for AI Assistants

### Adding Support for New GoPro Model
1. Identify new fourCC labels from binary dumps
2. Add label classes to `fourCC.py`
3. Register in `labels` dict
4. Handle in `BuildGPSPoints()` if GPS-related
5. Add test samples to `samples/`

### Adding New Output Format
1. Add generator function to `gpshelper.py`
2. Add CLI argument in `parseArgs()`
3. Call generator in `main_core()`
4. Update tests

### Debugging GPS Parsing
1. Use `-vvv` flag to see label parsing
2. Use `-vv` to dump binary data to `output.XX.bin`
3. Compare with expected samples

### Modifying FFmpeg Integration
- Edit `ffmpegtools.py`
- `_getMetadataTrackFromJSON()` for modern ffmpeg
- `_getMetadataTrackFromText()` for legacy versions

## Important Technical Details

### GPS Data Priority
When both GPS5 and GPS9 data exist, GPS9 is prioritized (see `_prioritize_gps9()`).

### Timestamp Handling
- GPS5: Uses GPSU timestamp + sample delta (1/18 Hz)
- GPS9: Uses days_since_2000 + secs_since_midnight
- Karma: Uses SYST label for timestamps

### GPMF Stream Structure
```
DEVC -> STRM -> [sensor data]
             -> SCAL (scale factors)
             -> GPS5/GPS9 (GPS data)
             -> GPSF (GPS fix status)
             -> GPSP (GPS precision)
```

### DOP (Dilution of Precision) Limits
```python
limits = {
    100: "Ideal",
    200: "Excellent",
    500: "Good",
    1000: "Moderate",
    2000: "Fair",
    9999: "Poor"
}
```

## GUI Development

Two Tkinter-based GUI applications exist:
- `gopro2gpx_gui_ENG.py` - English interface
- `gopro2gpx_gui_SPA.py` - Spanish interface

Use `--gui` flag to prevent `sys.exit()` calls when running from GUI.

## Building Windows Executable

```bash
pyinstaller instalador.spec
```

Uses `resource_path()` function for frozen executable compatibility.

## Reporting Issues

New/unknown fourCC labels should be reported at:
https://github.com/juanmcasillas/gopro2gpx/issues/new

Include the binary dump (`-vv` output) when reporting parsing issues.
