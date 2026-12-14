# Centrifugal Transmission Explorer (CTE)

**Stage-resolved optical transmission analysis under progressive centrifugal loading**

Version 0.1.0 — Research Preview

## Overview

Centrifugal Transmission Explorer (CTE) is a browser-based scientific visualization tool designed to analyze spatially and temporally resolved optical transmission profiles obtained by analytical centrifugation.

The application facilitates the investigation of colloidal suspension behavior under increasing centrifugal acceleration, without requiring programming knowledge or dedicated software installation.

## Features

- Import multiple SEPView TXT measurement files.
- Automatic identification of centrifugal loading stages.
- Automatic meniscus position estimation with manual verification.
- Absolute transmission heatmaps.
- Stage-relative transmission heatmaps.
- Customizable sample names and experimental groups.
- Adjustable spatial coordinates and color scales.
- Interactive transmission profile inspection.
- PNG, SVG and CSV export.
- Local browser-based data processing.

## Scientific Approach

The application provides two complementary visualization methods:

### Absolute Transmission

Displays spatial and temporal optical transmission distributions throughout the centrifugation experiment.

### Stage-Relative Transmission

Calculates local transmission changes relative to the final profiles of the preceding centrifugal stage, enabling investigation of the incremental optical response to increasing centrifugal loading.

## How to Use

1. Open the application using a web browser.
2. Import SEPView-compatible TXT measurement files.
3. Review the automatically suggested centrifugal stages.
4. Verify the estimated meniscus positions if meniscus-relative coordinates are required.
5. Select the desired visualization method.
6. Generate and export the transmission heatmaps.

## Data Privacy

The application is designed to process experimental data locally within the user's browser.

## Scientific Limitations

Optical transmission depends on both light scattering and absorption. Transmission changes should not be interpreted directly as separated mass, particle size or separation velocity.

Responses observed during sequential centrifugal loading may depend on the preceding loading history.

Automatic meniscus estimation requires researcher verification. The application is currently a research preview and has not undergone comprehensive independent validation.

## Compatibility

The application currently supports compatible SEPView TXT exports.

## Disclaimer

This is an independently developed research tool and is not affiliated with or endorsed by LUM GmbH or SEPView.

## Citation

Formal citation information and a version-specific DOI will be provided following the first archived software release.

## License

Licensing information will be established before public release.
