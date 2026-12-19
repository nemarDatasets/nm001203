[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001203-blue)](https://doi.org/10.82901/nemar.nm001203)

# TWC_USA (Konkoly et al., 2023)

## What this dataset is

BIDS (raw) EEG dataset: TWC_USA. This deposit contains 19 participant(s); 33 EEG recording(s); task(s): sleep. Source record: https://figshare.com/articles/dataset/TWC_USA/22106123.
Dream EEG and Mentation (DREAM) data set ======================================== Data set information -------------------- - Common name: TWC_USA - Full name: Two-way communicaton data from USA team - Authors: Karen R. Konkoly, Remington Mallett, Ken A. Paller - Location: Northwestern University - Year: 2021 - Set ID: 4 - Amendment: 1 - Corresponding author ID: 4 Previous publications: Konkoly, K. R., Appel, K., Chabani, E., Mangiaruga, A., Gott, J., Mallett, R., ... & Paller, K. A. (2021). Real-time dialogue between experimenters and dreamers during REM sleep. Current Biology, 31(7), 1417-1427. Correspondence: karenkonkoly2023@u.northwestern.edu Metadata -------- - Key ID: 5 - Date entered: 2023-02-08T03:09:10+00:00 - Number of samples: 33 - Number of subjects: 19 - Proportion REM: 61% - Proportion N1: 18% - Proportion N2: 18% - Proportion W: 0% - Proportion experience: 82% - Proportion no-experience: 15% - Proportion healthy: 100% - Provoked awakening: Some - Time of awakening: Mixed - Form of response: Structured - Date approved: 2023-02-09T05:50:12+00:00 How to decode data files ------------------------ * L-MSTD is an electrode on the left mastoid for if a back-up reference ch

This BIDS dataset contains 33 recordings (33 EDF) from 19 subject labels, 10.3 h of data in total (measured from the file headers).


## Citation and contact

Karen Konkoly, Ken Paller, Remington Mallett. "TWC_USA". https://figshare.com/articles/dataset/TWC_USA/22106123. This deposit packages that release into BIDS format.

## Source
Upstream record: TWC_USA (Konkoly et al., 2023), https://doi.org/10.6084/m9.figshare.22106123.v1 (version 1, CC-BY-4.0)
Associated publication: https://doi.org/10.1016/j.cub.2021.01.026 (Konkoly et al., Current Biology 2021), retrieved 2026-12-05.
Participant count: the upstream record text mentions 5 participants (counts as the authors wrote them, possibly per group, experiment or analysis), while the upstream file and folder names carry 19 distinct subject labels. The labels are used as-is; no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in EDF format found in the upstream record, one BIDS recording per upstream file. Subject (and, where present, session and run) labels come from the upstream file and folder names; the task label is explained below.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.
- The file names carry no task name; the task label `sleep` was taken from the upstream record text (the upstream record description names the paradigm 'polysomno' ("...periment for about 40 min during preparations for polysomnographic recordings, including EEG, EMG, and EOG, u..."); no file or folder name carries a task name).

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: everything in the 1 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Konkoly et al., Current Biology 2021, doi:10.1016/j.cub.2021.01.026): Reviewed and approved by the Institutional Review Board at Northwestern University, with written informed consent from all participants.

## At a glance

- 19 participant(s); 33 EEG recording(s); task(s): sleep; device (sidecar): n/a; sampling 1000.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Licence basis

The Figshare API record states no licence; the licence of this deposit (CC-BY-4.0) is taken from the DataCite rights of the record's DOI 10.6084/m9.figshare.22106123.v1.

## Ethics

From Konkoly et al. (2021, Current Biology 31(7), 1417-1427, doi:10.1016/j.cub.2021.01.026): All experimental procedures involving human participants were reviewed and approved by the Institutional Review Board at Northwestern University, and all participants provided written informed consent. Note on participant count: DREAM Set 4 metadata explicitly lists `Number of subjects: 19` across 33 recordings (the 5 participants figure refers only to the subset reported in the REM dialogue experiment).
