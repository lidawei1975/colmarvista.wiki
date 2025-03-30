<html>


  <p><b>Manual Phase Correction:</b> To manually adjust phase correction after processing a spectrum:</p>
  <ol>
    <li><b>Enable Reprocessing:</b> First, enable reprocessing for the desired spectrum. Note that imaginary data must be retained from the original processing for manual phase correction to work.</li>
    <li><b>Display Cross Section:</b> Select "Cross section" (instead of "projection") to display the 1D cross section. Then, hover your mouse cursor over the desired location on the 2D plot for at least 3 seconds (with "Pause the cursor" checked) or right click on the plot (with "Right click" checked) to activate the cross-section plot.</li>
    <li><b>Adjust Zero-Order Phase (P0):</b> Move your mouse cursor to either the direct or indirect dimension cross-section plot. Hold down the Shift key and use your mouse wheel to adjust P0 (zero-order phase correction). Each wheel event changes P0 by 1.0 degree. Use the Ctrl key for finer adjustments (0.2 degrees per event).</li>
    <li><b>Set Anchor Point:</b> Click on the cross-section plot to set an anchor point. Right-click to unset the anchor point.</li>
    <li><b>Adjust First-Order Phase (P1):</b> With an anchor point set, use the mouse wheel to adjust P1 (first-order phase correction). You can zoom and pan the plot to focus on other parts of the cross section. You can also switch to another cross section by relocating your mouse cursor on the 2D plot.</li>
    <li><b>Apply Phase Correction:</b> Once you are satisfied with the phase correction, click "Apply PC" to apply the changes to the 2D spectrum. The processing parameters in the form will be updated accordingly. Optionally, you can reprocess with the new phase correction values to correct any potential rounding errors.</li>
  </ol>
</li>

<p><b>Manual Phase Correction:</b> To manually adjust phase correction a uploaded nmrPipe .ft2 file</p>
<ol>
<li> Imaginary part of data must be retained in the ft2 file for this tool to work.
<li> Display cross section and run manual phase correction like above.
<li><b>Apply Phase Correction:</b> Once you are satisfied with the phase correction, click "Apply PC" to apply the changes to the 2D spectrum. The optimal phase correction values will be printed just after the "Apply PC" button, which can be copied to your own nmrPipe processing script. </li>
<li> Alternatively, you can also click the "Automatic PC" button to run an automatic phase correction. 

