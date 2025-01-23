<html>

  <p><b>Pseudo-3D Data Processing (Pre-processed Spectra):</b> To process pseudo-3D data from pre-processed spectra:</p>
  <ul>
    <li><b>Upload First Plane:</b> Upload the first plane of your pseudo-3D experiment. This should be a processed spectrum in a supported format.</li>
    <li><b>Peak Picking and Fitting (Plane 1):</b> Perform peak picking on the first plane using either Deep Picker or by uploading a pre-existing peak list. Optionally, edit the picked peaks and then perform peak fitting to obtain an optimal peak list for this plane.</li>
    <li><b>Upload Remaining Planes:</b> Upload the remaining processed planes of your pseudo-3D experiment. Ensure that the fitted peaks from plane 1 are visible on the plot.</li>
    <li><b>Run Pseudo-3D Fitting:</b> Run the pseudo-3D fitting process, selecting the appropriate line shape for your data.</li>
    <li><b>Optional Assignment Upload:</b> Optionally, upload an assignment file (Sparky .list). These assignments will be transferred to the fitted peaks from the pseudo-3D fitting.</li>
    <li><b>Download Results:</b> Download the results from the pseudo-3D fitting.</li>
  </ul>

  <p><b>Pseudo-3D Data Processing (Bruker FID Data):</b> To process pseudo-3D data directly from Bruker time-domain (FID) data:</p>
  <ul>
    <li><b>Process All Planes:</b> Upload the Bruker time-domain data. Initially, select the "Process the first plane only" option and click "Process." Make any necessary adjustments to the processing parameters. Then, select the "Process all planes" option and click "Process" again. This will process all planes sequentially and add them to the spectral list.</li>
    <li><b>Peak Picking and Fitting (All Planes):</b> Follow the steps outlined above for pre-processed spectra (Peak Picking and Fitting (Plane 1), Upload Remaining Planes, Run Pseudo-3D Fitting, Optional Assignment Upload, and Download Results) to complete the pseudo-3D analysis.</li>
  </ul>


