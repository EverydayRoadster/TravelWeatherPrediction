# Travel Weather Prediction Project Analysis

## Project Overview
This Go project downloads climate prediction maps from NOAA's CFSv2 seasonal forecasting system and combines multiple images to create robust weather forecasts for upcoming months. The application processes PNG images from the NOAA server, calculates dominant colors per pixel across all images, and generates composite visualizations.

## Project Structure
- `main.go`: Entry point that handles command-line arguments and orchestrates the workflow
- `download.go`: Contains functions for downloading images from NOAA servers and processing them
- `render.go`: Generates HTML visualization pages with the forecast results
- `template.html`: HTML template used to render the final forecast visualization

## Key Features
1. **Image Downloading**: Downloads seasonal climate anomaly maps from NOAA's CFSv2 system
2. **Image Processing**: Combines multiple ensemble forecasts into composite images
3. **Visualization Generation**: Creates HTML pages with interactive visualizations of weather forecasts
4. **Data Organization**: Automatically organizes downloaded data by variable (temperature, precipitation) and time period

## Implementation Details
- The application fetches data from `https://www.cpc.ncep.noaa.gov/products/CFSv2/`
- Supports multiple variables including Europe_T2m and Europe_Prec
- Uses three ensemble runs (E1, E2, E3) for each forecast
- Processes images to remove borders and convert to PNG format
- Generates composite images showing general forecasts, tendencies, and confidence levels

## Update Date Parsing
I've added functionality to parse the update date from the NOAA webpage:
- Fetches content from `https://www.cpc.ncep.noaa.gov/products/CFSv2/CFSv2seasonal.shtml`
- Extracts date information in format "(Updated: Tue Dec 15 13:31:32 UTC 2026)"
- Returns a proper `time.Time` type for further processing

## Usage Instructions
The application can be run with command-line arguments:
```
go run . [flags]
```

Available flags:
- `-renderMode`: Set to "general", "tendency", or "confidence" (default: "all")
- `-input`: Directory containing PNG images (default: ~/.noaa)
- `-output`: Directory for result PNG images (default: ".")
- `-cleanupDays`: Number of days to keep daily download files (default: 12)

## Testing Instructions
For test executions, use the -output flag with directory set to "generated":
```
go run . -output generated
```

This ensures that test outputs are directed to the correct location as specified in launch.json.