# RF Lab

Open index.html in a browser. The Instruments tab opens the first measurement. Use the measurement selector to choose another procedure. The original interactive plots are under Test bench.

## Explore the 13 connection diagrams

Each instrument exercise has a diagram above its controls. Select a cable, jack or numbered connection to highlight the endpoints and read what the cable does. The orange outline identifies the selected connection.

- Follow procedure changes the layout with the calibration, DUT insertion and DC probing steps. You can also select a layout manually.
- Practice wiring hides the cables. Select pairs of ports to connect them in either order. Use Show a hint when you need help. Select Show diagram to leave practice. The wiring exercise is independent of the instrument simulation and does not energize or control any hardware.
- View wiring returns from the instrument panel to the current layout. Go to controls jumps back to the instrument.
- On a phone, select Enlarge and scroll sideways to inspect ports. Practice uses the enlarged view. Fit diagram shows the entire setup.
- These drawings focus on measurement paths. Mains wiring, thermal fixtures, ancillary controls and device-specific protection may be omitted. The example bias connections assume integrated modules. Use the actual manual and test plan for real devices.

## Operate the instrument

1. Read the setup below the panel to see the signal path, assumptions and precautions. The adjacent procedure lists all steps and expected results.
2. Select the highlighted front-panel function. The blue softkeys beside the screen change with the selected function. On phones the softkeys sit below the screen.
3. For numbers, use the keypad, then press the unit softkey. Use ± to change sign. You can also type a number and press Enter. Clear erases an entry. The knob responds to vertical drags and the arrows make fine adjustments.
4. For menu choices, press the requested softkey. The guide checks each action and advances when the target is met. Connect and calibration controls represent virtual operations.
5. Choose Free practice to load a working configuration and experiment. Preset clears the configuration for independent setup. Changing acquisition settings can require another calibration or sweep. Guided setup restarts the procedure.
6. The progress counter includes 10 lessons, 7 challenges and 8 instrument procedures. The original Test bench guided lab remains optional. Completed items are saved locally. Changing exercises resets the active bench state.

## Measurements

- Fixed-frequency power sweep, output power, gain and 1 dB compression
- Two-port VNA calibration, S21, S11, return loss and VSWR
- Spectrum analysis, peak search and harmonic delta markers
- CW generator level, cable loss and power sensor
- Coupled PA output, external loss correction and watts
- Noise figure calibration, gain and estimated sensitivity
- Supply and DMM measurements at two reference points
- Single-shot oscilloscope triggering and minimum rail voltage

These are family-level teaching panels inspired by Keysight equipment. Menu names, calibration and device connections are simplified. Use the reference links on the setup cards for additional reading. Use an approved procedure and model-specific manual for real equipment.

## Publish with GitHub Pages

1. Extract the ZIP. Create a new repository on GitHub, for example rf-lab. Use a public repository for GitHub Free if you want a public site. Only upload material you intend to make public.
2. Choose Add file → Upload files. Drag index.html into the top level of the repository. Commit the upload to main. The README is optional. No build step or dependencies are needed.
3. Open Settings → Pages. Under Build and deployment choose Deploy from a branch. Select main and /(root), then Save.
4. When the deployment completes, open Visit site from Pages. For a repository called rf-lab, the typical address is https://YOUR-USERNAME.github.io/rf-lab/.
5. Verify that changing input power moves the graph marker. Complete a lesson, refresh the page and check the progress count.

If the site gives a 404, verify the branch and folder, lowercase index.html, and the Pages workflow in Actions. Do not upload the ZIP itself.

[GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Scope

Progress uses local browser storage. It does not sync between browsers, devices, or the downloaded and hosted copies. Private browsing and file URLs can limit persistence. External reading links require internet access.

The simulations use fictional band-specific devices. The spectrum display ends at 15 GHz. Higher frequencies in other views are conceptual. The instrument guide references Keysight families for orientation. It does not control hardware or replicate model-specific menus. See the footer for model assumptions. Follow the approved test plan and equipment documentation for actual hardware.
