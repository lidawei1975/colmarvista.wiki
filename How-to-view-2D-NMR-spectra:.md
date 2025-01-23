```html
<h2>NMR Spectrum Viewer and Processor</h2>

<p>This web-based tool allows you to view and process 2D NMR spectra. It is part of the frontend for the more advanced <a href="https://spin.ccic.osu.edu">COLMAR deep picker</a> server.</p>

<h3>Uploading Spectra</h3>

<ol>
  <li>Upload one or more 2D NMR spectra in the following formats: nmrPipe (.ft2), Sparky (.ucsf), or Topspin (.txt converted using <code>totxt</code>).
    <ul>
      <li>Use the 'Choose File' button above to select your files.</li>
      <li>Drag and drop files directly into the dashed area labeled 'Uploaded Spectra'.
        <ul>
          <li>Dropping a folder will process all supported files within the folder sequentially.</li>
        </ul>
      </li>
    </ul>
  </li>
</ol>

<h3>Contour Levels</h3>

<ol start="2">
  <li>The server automatically estimates the noise level for each uploaded spectrum. By default:
    <ul>
      <li>The lowest contour level is set at 5.5 times the noise level.</li>
      <li>Each subsequent level is 1.5 times the previous level, until reaching the spectral maximum.</li>
    </ul>
    <p>You can adjust these values and recalculate the contour levels. You can also:</p>
    <ul>
      <li>Add a new lowest contour level (logarithmic scale) by clicking the down button.</li>
      <li>Use the slider to set the lowest visible contour level without recalculating all other levels.</li>
      <li>Change the color of each spectrum.</li>
    </ul>
  </li>
</ol>

<h3>Interacting with the Plot</h3>

<ol start="3">
  <li>Zoom in by brushing an area in the main plot. Use the buttons to zoom out, zoom back to full view, or reset all zooms.</li>
  <li>Drag and drop spectra to reorder them on the plot.</li>
  <li>View horizontal and vertical cross sections of the last spectrum in the list.</li>
</ol>
```

Key changes and explanations:

*   **Headings:** Used `<h2>` for the main title and `<h3>` for section titles.
*   **Paragraphs:** Wrapped introductory text in `<p>` tags.
*   **Ordered Lists:** Used `<ol>` (ordered list) for numbered steps. The `start="2"` and `start="3"` attributes ensure the numbering continues correctly across sections.
*   **Unordered Lists:** Used `<ul>` (unordered list) for bullet points within steps.
*   **Code Formatting:** Used `<code>` tags to format the `totxt` command.
*   **Links:** The link to COLMAR is now correctly formatted with an `<a>` tag.
*   **Indentation:** Added indentation to improve readability of the HTML structure.

This HTML will render the instructions in a well-structured and readable format in a web browser.
