[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000988-blue)](https://doi.org/10.82901/nemar.nm000988)

# A diffuse optical tomography system to scan acute traumatic brain injury patients in the intensive care unit: a prospective study on healthy volunteers

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds
the trial-averaged optical-density change of one volunteer around the Valsalva manoeuvre, at 690 and 830 nm (array `data` of the authors' `dataChannelSpace.mat`).

The figshare record says: "Participants were scanned with a frequency-domain near-infrared spectroscopy device, during 5 Valsalva maneuvers (VM), in a simulated ICU environment." It does not describe how the channel-space array was computed; see the paper (doi:10.1117/1.jbo.30.s2.s23912).

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- 20 participants, 20 files. Task labels (files): valsalva (20).
- Each file is one averaged response of 50.5 s sampled at 2 Hz: optical-density change per source-detector pair at 690 and 830 nm (240 measurement columns).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the
  events file marks the stimulus onset inside the averaged window as stored in the source.
- The source array has no time vector. The 101 samples are written with a 0-50 s time axis (2 Hz); this axis was reconstructed by the converter from the paper's description of a 50 s window (20 s before, 10 s manoeuvre, 20 s after) and should be treated as approximate. Channels that are NaN in the source are kept as NaN (no value was substituted). The source array has 22 entries while the record text mentions 18 volunteers; entries 14 and 15 are identical in the source file, so sub-15 was removed, and sub-03 was removed because more than half of its channels (50.4%) are NaN. One file contains measurement columns that are entirely zero in the source. Subject labels are the positions in the source array and were not renumbered.

## Conversion done for NEMAR
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Source and licence
- Source record: https://figshare.com/articles/dataset/A_diffuse_optical_tomography_system_to_scan_acute_traumatic_brain_injury_patients_in_the_intensive_care_unit_a_prospective_study_on_healthy_volunteers/25866682/1 (doi:10.6084/m9.figshare.25866682), licence CC-BY-4.0.
- Record creators: Antonio Maria Chiarelli.
- Associated paper(s): https://doi.org/10.1117/1.jbo.30.s2.s23912

## Ethics
The study was conformed to the Declaration of Helsinki and was approved by the East of England-Essex Research Ethics Committee on September 22, 2017. (europepmc:PMC12443069 (doi:10.1117/1.jbo.30.s2.s23912))
## SNIRF container notes
- The data type label is `dOD`, the SNIRF name for change in optical density (it was written as `OD` before).
- All 20 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
