# RF Lab

Open index.html in a browser. The Instruments tab opens the first measurement. Use the measurement selector to choose another procedure. The original interactive plots are under Test bench.

## Compare external padding and calibration

Open Test bench → Gain + Pout. The panel above the graph controls external attenuators. It uses the same physical loss settings as Configure analyzer. The output pad is counted once. The input pad is additional to the input cable. Cable loss, output coupling and other loss settings are in Configure analyzer.

### Your normal setup

A simulates a fresh calibration through the entire current path, including external input and output pads. Use DUT input and DUT output as the references, with both corrections enabled. In this ideal simulation moving a pad in A also recalibrates immediately. On physical equipment, changing the path can invalidate an existing calibration. The app does not perform real calibration.

When both corrections are accurate, the DUT curve is unchanged by ideal external padding with a linear receiver. The generator setting needed for each DUT input and the power reaching the receiver still change. See Signal path at M1 for these readings. The simulation has unlimited source headroom and constant matched losses. It does not model mismatches, damage limits, frequency-dependent calibration error or instrument firmware.

### Compare A, B and C

- A uses the current input and output path losses as corrections.
- B uses manually entered TOTAL corrections on each side. Use current losses copies the physical losses once. B then stays fixed until edited. B and A agree when these values match.
- C uses the frozen pair of corrections. In C, click Freeze current losses before changing a pad, or use Freeze current losses for C in the reference panel. Zero corrections sets both frozen values to zero. The initial PA example uses 0 dB input loss and 40 dB output loss as its original calibration.
- The table below the graph compares all three cases at the same indicated X. Source drive can differ among modes. Values in the comparison table exclude optional simulated scatter.

For a quick experiment, choose Load comparison → Add 3 dB at input. This loads a fresh example and stores the original A trace. The solid C traces use the old calibration. With receiver compression off, the apparent input compression point shifts from about 13.84 to 16.84 dBm. Select A to align the curves. Select B, then Use current losses to reproduce A. Repeat with the output pad example. Here C reduces displayed output and gain by 3 dB without changing the apparent input knee. Save custom setup changes before loading a comparison.

### Reference planes, markers and receiver compression

The numerical sweep bounds, M1 and M2 refer to the displayed X-axis. With X set to Generator or input correction off, X is the actual generator setting. With DUT input selected and correction enabled, X is the estimated DUT drive. Y2 is either the receiver reading or the corrected DUT output estimate. Gain always equals displayed Y2 minus X. A mismatched correction changes these indicated values.

If L is the actual path loss and C is the applied correction, then source = X + C_in, actual DUT input = source − L_in, receiver input = actual DUT output − L_out, and Y2 = indicated receiver reading + C_out. The modeled receiver can lose gain as its input rises. No linear correction can restore this nonlinear loss.

Select Store trace to freeze both traces and their apparent P1dB for this session. Solid traces are live, dashed traces are stored. A fully aligned trace may hide its dashed counterpart. Use M1 to inspect a point on both curves and Pin M2 for a second reference on the live curve. The noise-free comparison at M1 uses the mathematical model between sampled points. Find P1dB selects the sample nearest the apparent 1 dB point. If the point falls outside the span, widen the sweep to see it. The true DUT point is reported separately.

The Receiver overload example compares 40 dB and 30 dB of output attenuation with a fictional +5 dBm receiver input P1dB. To see why the apparent knee moves, inspect DUT and receiver compression at M1. This simulation is independent of the guided instrument exercises. It does not specify suitable physical attenuation for real equipment.

Save & apply and JSON export retain pad values, correction pairs, mode, reference selections, receiver options and markers. The temporary trace overlay is separate and clears on reset or reload. CSV includes the simulated physical and displayed values.

## Tune the Test bench

Enter a CW frequency in GHz or MHz and select Set or press Enter. You can also drag the slider or select a step size and use the minus and plus buttons. Steps range from 1 kHz to 1 GHz. Direct entry chooses the appropriate supported band. A shared band edge stays in the current band if possible. Selecting a band manually tunes to its center. Above 15 GHz the model is theoretical.

For example, enter 9750 MHz for 9.75 GHz and choose a 25 MHz step. Press + once to reach 9.775 GHz. The lab profile changes gain with frequency. The fixed custom gain and compression model keeps its specified response. Use Configure analyzer and Save & apply to store the active CW frequency with the power sweep.

In S-parameters, the frequency field moves the marker. Open Frequency sweep and enter start and stop in GHz within one band, at least 1 MHz apart. Select Apply span or Full band. Tuning outside a custom span restores the full band. This view range is temporary.

## Recreate a power-sweep setup

Open Test bench and select Gain + Pout. The default horizontal axis is indicated input power at the DUT. The teal left axis shows gain in dB, and the amber right axis shows output power in dBm. Use Expand display for a larger view. The curves use independent scales. A visual crossing has no particular physical meaning.

1. Open Configure analyzer and give the setup a non-sensitive name. Choose PA or LNA, technology, band, CW frequency and temperature. Frequencies above 15 GHz are theoretical examples.
2. Use the lab model or choose Custom gain & P1dB. For the custom response, supply the small-signal gain and OUTPUT compression point for your chosen conditions. If an input compression point is specified instead, add the small-signal gain and subtract 1 dB to get the output compression point. The custom values stay fixed when changing the condition labels.
3. Set start and stop power at the DUT input and choose 2–2001 points. For a uniform step, point count equals 1 + (stop − start) / step when that yields an integer. If you have source readings, subtract the input path loss first. For example, with a 2 dB input cable, a −8 to +20 dBm source sweep delivers −10 to +18 dBm to the DUT.
4. Enter positive path losses at the test frequency. A 30 dB directional coupler and 10 dB output pad give 40 dB of sample loss before additional cables. If the displayed receiver value is already corrected, avoid adding a correction twice. A corrects the entire current path. B and C may leave a residual error.
5. Set the two vertical ranges independently. Leave both bounds for an axis blank for automatic scaling. To use divisions, open Convert scale per division, enter the center value and scale, and select Set axis bounds. The grid uses ten vertical divisions. At 2 dB/div and a 20 dB center, the gain axis spans 10 to 30 dB.
6. Set M1 and optionally M2. The optional gain and power thresholds are checked at M1 only. These are teaching comparisons, not a production acceptance or uncertainty rule.
7. The ideal sweep uses zero simulated scatter. For an illustrative bandwidth and averaging effect, set nonzero scatter. Bandwidth and averaging change scatter only. There is no measurement timing or hardware model.
8. Select Save & apply. Use Recall, then Apply, to restore a local profile. To transfer profiles, use Export JSON, then Import JSON and Save & apply on the other device. Profiles are separate from lesson progress. Custom analyzer setups are local to the Test bench. The guided instrument exercises keep their own parameters.
9. Select either trace to move M1, or use the arrow buttons. Pin M2 to hold a reference, then move M1 to see changes. Find P1dB selects the sampled point nearest the theoretical compression point. The true DUT point and apparent point appear below the chart. Export CSV saves the current simulated sweep, including corrected and raw levels.
10. In Instruments, choose the first exercise and Free practice. Use Response → Gain + Pout for a dual readout on the panel. Copy sweep to Test bench carries the exercise's CW frequency, start, stop and marker into an editable profile. Save any unsaved bench settings before copying.

RF Lab cannot read Keysight state files, communicate with hardware or verify real device limits. All station settings are simulated. Use approved test limits and setup documentation for actual assemblies. Keep proprietary information and real production data out of public repositories.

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
