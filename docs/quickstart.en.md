# Aurora quick start

[简体中文](quickstart.zh-CN.md) · [Overview](../README.en.md)

Copy the synthetic data to a writable folder. Use **File → Open project** or **Import data** to prepare separate samples A and B. Check BE and its units, the intensity channel, and the sample assignment of each C1s and O1s measurement.

1. Select A’s C1s and open **Per-sample energy correction**. Review the located point, the default target of 284.8 eV, and affected regions. After applying, inspect both samples. **Restore imported BE** returns to the retained input axis.
2. Add components if needed and choose **Re-optimize**. Inspect residuals and quality messages. **Edit peaks** starts at the optimized values. Cancel to keep the previous result.
3. Open **Literature References → Near selected peak** and **Compare on plot** for an author’s fact. Review material, energy scale, and peak role before adopting an interpretation.
4. Review and confirm the numerical result if formal export is needed. In **Results & export…**, inspect the current spectrum and apply a page or export Excel. Close the dialog, use **File → Save project as**, and reopen to verify. The plot toolbar can also save the current preview.

See the [complete manuals](manuals/README.md) for controls and recovery.
