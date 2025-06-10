<HTML>
<h2>NMR Spectrum Viewer and Processor</h2>

<p>This web-based tool allows you to view and process 2D NMR spectra.</p>

<h3>Uploading Spectra</h3>
<ul>
  <li>Upload one or more 2D NMR spectra in the following formats: nmrPipe (.ft2), Sparky (.ucsf), or Topspin (.txt converted using <code>totxt</code>). Use the 'Choose File' button above to select your files.</li>
  <li>Alternatively, drag and drop files directly into the dashed area labeled 'Frequency domain spectra'.
    <ul>
      <li>Dropping a folder will process all supported files within the folder sequentially.</li>
    </ul>
  </li>
</ul>

<h3>Contour Levels</h3>
<ul>
  <li>Positive and negative contours are calculated and drawn separately.</li>
  <li><b>Automatic Noise Estimation and Default Levels:</b> The server automatically estimates the noise level for each uploaded spectrum. By default, contour levels are calculated on a logarithmic scale with:
    <ul>
      <li>The lowest contour level set to 5.5 times the estimated noise level.</li>
      <li>Each subsequent level set to 1.5 times the previous level, up to the spectral maximum.</li>
    </ul>
  </li>
  <li><b>Linear vs. Logarithmic Contours:</b> While the default is a logarithmic scale, you can switch to linear scale contours using the "# of linear contours" input and the adjacent button. Linear contours can more intuitively represent relative peak heights but are less suitable for spectra with very high dynamic ranges.</li>
  <li><b>Adjusting Contour Display:</b> You can further customize the contour display by:
    <ul>
      <li>Adding a new lowest contour level (logarithmic scale) by clicking the down button.</li>
      <li>Using the slider to adjust the lowest *visible* contour level without recalculating all levels.</li>
      <li>Changing the color of each spectrum.</li>
    </ul>
  </li>
</ul>

<h3>Interacting with the Plot</h3>

<ul>
  <li><b>Zooming:</b> Brush an area in the main plot to zoom in. Use the provided buttons to zoom out, return to the full view, or reset all zoom levels.</li>
  <li><b>Zooming (1D Plots):</b> On the two 1D plots, drag to pan and use the mouse wheel to zoom. The viewing regions of the 2D plot and the 1D plots are synchronized.</li>
  <li><b>Reordering Spectra:</b> When multiple spectra are loaded, drag and drop them to reorder their display on the plot. Spectra listed later will be drawn on top of earlier spectra.</li>
  <li><b>Viewing Cross Sections:</b> To view horizontal and vertical cross sections of a spectrum, select its "Cross Section" or "Projection" checkbox. When viewing cross sections, hover your mouse cursor over the desired location on the 2D plot for at least 3 seconds (with "Pause the cursor" checked) to activate the cross-section plot or right click on the plot (with "Right click" checked). Only one spectrum can be selected.</li>
</ul>

<h3>How to Use the Magnifying Glass Tool (on contour plot only) </h3>
<ul>
        <li><strong>Enable/Disable</strong>: Toggle the tool on or off (left-top of plot)</li>
        <li><strong>Adjust Magnification</strong>: Set ratio (e.g., 4, 10).</li>
        <li><strong>Set Size</strong>: Adjust the magnifier size as a percentage of the plot.</li>
        <li><strong>Use the Magnifier</strong>: Move the cursor over the plot to zoom in.</li>
        <li><strong>Disable</strong>: Turn it off when not needed.</li>
</ul>

<h3>Sync View Across Windows/Tabs</h3>
        <ul>
            <li>
                <p>Plots from different windows or tabs are synchronized to the same <strong>ppm range</strong> if they share the same group number, which can be edited by the user.</p>
            </li>
            <li>
                <p>This only works for the same user on browsers with user profile support (Chrome, Edge, Firefox).</p>
            </li>
        </ul>

<h3> Download plot for publication</h3>
<ul>
  <li>The user can click the download button to save the current 2D contour plot as a PNG file. The downloaded image will match the on-screen dimensions in pixels.</li>
  <li>COLMARvista also offers an option to increase the resolution of the downloaded file, up to 10 times the original size.</li>
  <li>The user can also customize the plot label font size to achieve optimal visualization.</li>
</ul>

