## Installation

To install this plugin in OctoPrint, open the web interface, go to `Settings -> Plugin Manager -> + Get More` and enter "BedCheckAI" into the Search.
Then click the "Install" button on the right side of the "BedCheckAI" plugin.

Once installed, restart OctoPrint.

## Usage
**Getting started with the plugin.**
  1. Navigate to the Plugins settings page at `Settings -> Plugins -> Bed Check AI`
  2. Enter the correct **snapshot** URL for your setup. Verify the snapshot URL is correct by entering it into the browser and ensuring it returns the still image of the current frame, not the live feed.
  3. Set the rest of your settings accordingly. Visit [https://app.printpal.io](https://app.printpal.io) and register an account to get your Free API key and provides unlimited usage. The Detection Threshold is set to a default of 0.05. Determine the right threshold in the next steps.

**Threshold Setup**

The Threshold is the value at which the bed will be classified as `CLEAR vs NOT CLEAR`.

The algorithm uses a baseline image of the bed and compares the detected bed area against it. The algorithm only compares the pixels that are in the area of the baseline bed, so new items that are in the frame but not on the bed will not be considered. 

If the `Current Loss` is reported to be greater than the set `Threshold`, then the print bed is classified as `NOT CLEAR`

If the `Current Loss` is reported to be less than the set `Threshold`, then the print bed is classified as `CLEAR`

## Notes
  1. The camera must be in the same location and orientation with respect to the print bed
  2. Use a macro or a set of G-Code instructions that places the bed in a known location that is clear and free of obstructions prior to calling the Bed Checking function