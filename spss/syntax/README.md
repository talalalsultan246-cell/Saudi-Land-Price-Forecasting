# SPSS syntax archive

Three distinct scripts were recovered from the final submission archive. The fourth archived `.sps` file, `DSC542_Holt_Winters_Both_Models_Output.spv.sps`, is byte-identical to the multiplicative Holt–Winters script and is retained for archival fidelity.

- [Additive decomposition](DSC542_Decomposition_Additive.sps)
- [Multiplicative decomposition](DSC542_Decomposition_Multiplicative.sps)
- [Multiplicative Holt–Winters](DSC542_Holt_Winters_Multiplicative.sps)

The original additive Holt–Winters syntax file is not present in the archive; a documented example is available in the [illustrated guide](../../docs/SPSS-guide.md). Open a clean compatible dataset in IBM SPSS Statistics 26, ensure the active dataset is named DataSet1, and run the relevant script. The scripts use 36 training quarters. The Holt–Winters script defines quarterly dates and predicts through the end of the dataset. These scripts have not been rerun during repository migration. Original binary SAV and SPV files are available in the [artifact index](../../docs/artifact-index.md).
