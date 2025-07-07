<h3>Processing Bruker Data</h3>
<ol>
 <li><b>Files upload.</li>
<ul>
  <li>
    <p><b>Supported experiment:</b> Currently, the tool supports 1D data. It also requires Bruker Topspin version <b> >=3.0.</p>
  </li>
  <li>
    <p><b>Direct Dimension Files:</b> Upload the FID file (typically named `fid` or `ser`) and the acquisition file (typically named `acqus`) for the direct dimension.</p>
  </li>
  <li>
    <p><b>Drag and Drop:</b> Alternatively, you can drag and drop the entire Bruker folder (containing the required files) into the designated area.</p>
  </li>
</ul>


<li>
  <p><b>Processing Parameters:</b> The tool performs automatic phase correction by default, and the resulting phase correction values are populated in the input form. Other processing parameters (such as apodization and zero-filling) can be set as needed, using the same syntax as nmrPipe. Default values are suitable for most cases. Retaining imaginary data is required if manual phase correction is desired.</p>
</li>

<li><b>TODO: manual phase correction tool</b></li>

  <li>
    <p><b>Process Spectrum:</b> Click "Upload experimental files and process" to begin processing the spectrum.</p>
  </li>
<li>
  <p><b>Reprocessing:</b> To reprocess a spectrum, select it in the spectra list and click the "Reprocess" button. The selected spectrum will be highlighted in both the spectral list and the processing input form. Make your changes in the processing form, and then click the "Reprocess" button again to apply the changes. Click the "Quit reprocessing" button in the spectral list when finished.</p>
</li>
</ol>