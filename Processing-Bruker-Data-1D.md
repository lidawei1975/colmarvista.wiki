<h3>Processing Bruker Data</h3>
<ol>
 <li><b>Files upload.</li>
<ul>
  <li>
    <p><b>Supported experiment:</b> Currently, the tool supports 2D and pseudo-3D data. For Non-Uniform Sampling (NUS) experiments, only 2D data is supported. It also requires Bruker Topspin version <b> >=3.0 </b> and it only supports <b>Echo-antiecho or State-TPPI</b> mode along indirect dimension.</p>
  </li>
  <li>
    <p><b>Direct Dimension Files:</b> Upload the FID file (typically named `fid` or `ser`) and the acquisition file (typically named `acqus`) for the direct dimension.</p>
  </li>
  <li>
    <p><b>Indirect Dimension File:</b> Upload the acquisition file for the indirect dimension (typically named `acqu2s`, or `acqu3s` for some pseudo-3D).</p>
  </li>
  <li>
    <p><b>NUS Experiments:</b> For NUS experiments, upload the NUS list file (typically named `nuslist`). Indirect phase correction must be provided in the processing part.</p>
  </li>
  <li>
    <p><b>Drag and Drop:</b> Alternatively, you can drag and drop the entire Bruker folder (containing the required files) into the designated area.</p>
  </li>
</ul>


<li>
  <p><b>Processing Parameters:</b> The tool performs automatic phase correction along both dimensions by default, and the resulting phase correction values are populated in the input form. Other processing parameters (such as apodization and zero-filling) can be set as needed, using the same syntax as nmrPipe. Default values are suitable for most cases. Retaining imaginary data is recommended if manual phase correction is desired.</p>
</li>


  <li>
    <p><b>Process Spectrum:</b> Click "Upload experimental files and process" to begin processing the spectrum.</p>
  </li>
<li>
  <p><b>Reprocessing:</b> To reprocess a spectrum, select it in the spectra list and click the "Reprocess" button. The selected spectrum will be highlighted in both the spectral list and the processing input form. Make your changes in the processing form, and then click the "Reprocess" button again to apply the changes. Click the "Quit reprocessing" button in the spectral list when finished.</p>
</li>
</ol>