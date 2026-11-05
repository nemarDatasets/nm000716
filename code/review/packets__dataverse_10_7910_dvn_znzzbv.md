# Review packet: dataverse_10_7910_dvn_znzzbv

- cid: dataverse:10.7910/dvn/znzzbv | family: homer_nirs | census format: nirs | device: unknown | licence: CC0-1.0 | census hours 5.3 | census participants 18
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/dataverse_10_7910_dvn_znzzbv/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/4efc8a880f/scripts/fnirs_bids (commit 4efc8a880f)
- dataset config: none (template defaults)

## Gate report
```json
{
 "id": "dataverse_10_7910_dvn_znzzbv",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 542,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 370,
   "warning:JSON_KEY_RECOMMENDED": 163,
   "warning:EVENTS_TSV_MISSING": 8,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 18,
  "ok": 18,
  "data_exact": 18,
  "n_times_ok": 18,
  "time_equal": 18,
  "mne_ok": 18
 },
 "events": {
  "expected": 530,
  "tsv": 530,
  "src_stim_rows": 530,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 106,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 106,
 "bytes": 298769350,
 "subjects": 18,
 "hours": 5.303,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format nirs; formats seen {'nirs': 18, 'duplicates_by_fingerprint': 0}; selected 18; ok 18; fail 0; subjects 18 (census measured 18); hours 5.303; subject rules {'auto:folder': 18}
- errors: 0
- first and last recordings (of 18):
  - {"bids": "sub-BZZ003/nirs/sub-BZZ003_task-unknown_nirs.snirf", "n_times_src": 21340, "n_times_out": 21340, "n_ch_src": 88, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 20.0, "duration_s": 1067.0, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 88}}
  - {"bids": "sub-BZZ004/nirs/sub-BZZ004_task-unknown_nirs.snirf", "n_times_src": 52600, "n_times_out": 52600, "n_ch_src": 88, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 50.0, "duration_s": 1052.0, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 88}}
  - {"bids": "sub-BZZ005/nirs/sub-BZZ005_task-unknown_nirs.snirf", "n_times_src": 20940, "n_times_out": 20940, "n_ch_src": 88, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 20.0, "duration_s": 1047.0, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 88}}
  - {"bids": "sub-BZZ027/nirs/sub-BZZ027_task-unknown_nirs.snirf", "n_times_src": 21460, "n_times_out": 21460, "n_ch_src": 88, "data_exact": true, "time_equal": true, "events_src": 53, "events_tsv": 53, "events_from": "reader_stim", "fs": 20.0, "duration_s": 1073.0, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted"], "types": {"NIRSCWAMPLITUDE": 88}}
  - {"bids": "sub-BZZ028/nirs/sub-BZZ028_task-unknown_nirs.snirf", "n_times_src": 21140, "n_times_out": 21140, "n_ch_src": 88, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 20.0, "duration_s": 1057.0, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 88}}
- aggregates over recordings: {'data_exact': 18, 'time_equal': 18, 'mne_ok': 18, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 18, 'events_from_reader_stim': 18}

## Tree (top level + first subject; tree total 106 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-BZZ003
- sub-BZZ004
- sub-BZZ005
- sub-BZZ007
- sub-BZZ008
- sub-BZZ009
- sub-BZZ014
- sub-BZZ016
- sub-BZZ018
- sub-BZZ019
- sub-BZZ020
- sub-BZZ021
- sub-BZZ023
- sub-BZZ024
- sub-BZZ025
- sub-BZZ026
- sub-BZZ027
- sub-BZZ028
- task-unknown_events.json
- sub-BZZ003/nirs/sub-BZZ003_coordsystem.json

## dataset_description.json
```
{
  "Name": "Replication Data for: fNIRS RSFC in Tinnitus",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC0-1.0",
  "Authors": [
    "San Juan, Juan"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.7910/dvn/znzzbv",
    "https://doi.org/10.1371/journal.pone.0179150"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "4efc8a880f",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.7910/dvn/znzzbv",
      "URL": "https://doi.org/10.7910/DVN/ZNZZBV"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1371/journal.pone.0179150)."
}

```
## participants.tsv
```
participant_id
sub-BZZ003
sub-BZZ004
sub-BZZ005
sub-BZZ007
sub-BZZ008
sub-BZZ009
sub-BZZ014
sub-BZZ016
sub-BZZ018
sub-BZZ019
sub-BZZ020
sub-BZZ021
sub-BZZ023
sub-BZZ024
sub-BZZ025
sub-BZZ026
sub-BZZ027
sub-BZZ028

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Replication Data for: fNIRS RSFC in Tinnitus

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This is the data for a manuscript titled "Tinnitus Alters Resting State Functional Connectivity (RSFC) in Human Auditory and Non-Auditory Brain Regions as Measured by Functional Near-Infrared Spectroscopy (fNIRS)" submitted to PLOS

## Source

- Repository: dataverse (dataverse:10.7910/dvn/znzzbv)
- Dataset DOI: https://doi.org/10.7910/dvn/znzzbv
- URL: https://doi.org/10.7910/DVN/ZNZZBV
- Creators (repository metadata): San Juan, Juan
- Publication year: 2017
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/legalcode)
- Associated paper: doi:10.1371/journal.pone.0179150 (Tinnitus alters resting state functional connectivity (RSFC) in human auditory and non-auditory brain regions as measured by functional near-infrared spectroscopy (fNIRS)) [paper link (confirmed, repo;reverse)]

## Contents of this copy

- Recordings converted: 18 of 18 selected (nirs files in the release); subjects: 18; total duration: 5.303 h.
- fNIRS recording files found by the census, by format: {'nirs': 18}. Only the nirs files were converted.
- Tasks (BIDS task labels): unknown.
- Wavelengths (census, nm): 690; 830.
- Signal type (census): Hb concentration (Homer procResult/dc); raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 1584}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 18 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Eight non-tinnitus controls (average age: 25.4±7.3 years, 5 men) and ten adults with subjective, bilateral tinnitus (average age: 48.7±16 years; 6 men) particip"
- Paper text on mean age (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Eight non-tinnitus controls (average age: 25.4±7.3 years, 5 men) and ten adults with subjective, bilateral tinnitus (average age: 48.7±16 years; 6 men) particip"
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Eight non-tinnitus controls (average age: 25.4±7.3 years, 5 men) and ten adults with subjective, bilateral tinnitus (average age: 48.7±16 years; 6 men) particip"
- Census value, population: clinical: tinnitus (source: metadata text).

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 18 of 18 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted; procResult (processed output) in the source is not converted.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 530 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census: 1; Rest; Hz750; BBN; Hz8000.


```
## sample sub-BZZ003/nirs/sub-BZZ003_task-unknown_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 20.0,
  "NIRSChannelCount": 88,
  "NIRSSourceOptodeCount": 16,
  "NIRSDetectorOptodeCount": 24,
  "RecordingDuration": 1067.0,
  "RecordingType": "continuous"
}

```
## sample sub-BZZ003/nirs/sub-BZZ003_task-unknown_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 690	NIRSCWAMPLITUDE	S1	D1	690.0	n/a	good
S1_D2 690	NIRSCWAMPLITUDE	S1	D2	690.0	n/a	good
S1_D3 690	NIRSCWAMPLITUDE	S1	D3	690.0	n/a	good
S2_D1 690	NIRSCWAMPLITUDE	S2	D1	690.0	n/a	good
S2_D3 690	NIRSCWAMPLITUDE	S2	D3	690.0	n/a	good
S2_D5 690	NIRSCWAMPLITUDE	S2	D5	690.0	n/a	good
S3_D2 690	NIRSCWAMPLITUDE	S3	D2	690.0	n/a	good
S3_D3 690	NIRSCWAMPLITUDE	S3	D3	690.0	n/a	good
S3_D4 690	NIRSCWAMPLITUDE	S3	D4	690.0	n/a	good
S4_D3 690	NIRSCWAMPLITUDE	S4	D3	690.0	n/a	good
S4_D4 690	NIRSCWAMPLITUDE	S4	D4	690.0	n/a	good
S4_D5 690	NIRSCWAMPLITUDE	S4	D5	690.0	n/a	good
S4_D6 690	NIRSCWAMPLITUDE	S4	D6	690.0	n/a	good
S5_D5 690	NIRSCWAMPLITUDE	S5	D5	690.0	n/a	good
S5_D6 690	NIRSCWAMPLITUDE	S5	D6	690.0	n/a	good
S5_D7 690	NIRSCWAMPLITUDE	S5	D7	690.0	n/a	good
S6_D4 690	NIRSCWAMPLITUDE	S6	D4	690.0	n/a	good
S6_D6 690	NIRSCWAMPLITUDE	S6	D6	690.0	n/a	good
S6_D8 690	NIRSCWAMPLITUDE	S6	D8	690.0	n/a	good
S7_D6 690	NIRSCWAMPLITUDE	S7	D6	690.0	n/a	good
S7_D7 690	NIRSCWAMPLITUDE	S7	D7	690.0	n/a	good
S7_D8 690	NIRSCWAMPLITUDE	S7	D8	690.0	n/a	good
S9_D17 690	NIRSCWAMPLITUDE	S9	D17	690.0	n/a	good
S9_D18 690	NIRSCWAMPLITUDE	S9	D18	690.0	n/a	good
S9_D23 690	NIRSCWAMPLITUDE	S9	D23	690.0	n/a	good
S10_D17 690	NIRSCWAMPLITUDE	S10	D17	690.0	n/a	good
S10_D19 690	NIRSCWAMPLITUDE	S10	D19	690.0	n/a	good
S10_D24 690	NIRSCWAMPLITUDE	S10	D24	690.0	n/a	good
S11_D17 690	NIRSCWAMPLITUDE	S11	D17	690.0	n/a	good
S11_D18 690	NIRSCWAMPLITUDE	S11	D18	690.0	n/a	good
S11_D1
```
## sample sub-BZZ003/nirs/sub-BZZ003_task-unknown_events.tsv
```

```
## sample sub-BZZ003/nirs/sub-BZZ003_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	149.0	29.0	n/a	n/a	n/a	n/a
S2	source	179.0	0.0	n/a	n/a	n/a	n/a
S3	source	179.0	59.0	n/a	n/a	n/a	n/a
S4	source	209.0	29.0	n/a	n/a	n/a	n/a
S5	source	239.0	0.0	n/a	n/a	n/a	n/a
S6	source	239.0	59.0	n/a	n/a	n/a	n/a
S7	source	269.0	29.0	n/a	n/a	n/a	n/a
S8	source	350.0	-10.0	n/a	n/a	n/a	n/a
S9	source	439.0	0.0	n/a	n/a	n/a	n/a
S10	source	439.0	59.0	n/a	n/a	n/a	n/a
S11	source	469.0	29.0	n/a	n/a	n/a	n/a
S12	source	499.0	0.0	n/a	n/a	n/a	n/a
S13	source	350.0	-10.0	n/a	n/a	n/a	n/a
S14	source	499.0	59.0	n/a	n/a	n/a	n/a
S15	source	529.0	29.0	n/a	n/a	n/a	n/a
S16	source	409.0	29.0	n/a	n/a	n/a	n/a
D1	detector	149.0	0.0	n/a	n/a	n/a	n/a
D2	detector	149.0	59.0	n/a	n/a	n/a	n/a
D3	detector	179.0	29.0	n/a	n/a	n/a	n/a
D4	detector	209.0	59.0	n/a	n/a	n/a	n/a
D5	detector	209.0	0.0	n/a	n/a	n/a	n/a
D6	detector	239.0	29.0	n/a	n/a	n/a	n/a
D7	detector	269.0	0.0	n/a	n/a	n/a	n/a
D8	detector	269.0	59.0	n/a	n/a	n/a	n/a
D9	detector	350.0	-1.0	n/a	n/a	n/a	n/a
D10	detector	350.0	-1.0	n/a	n/a	n/a	n/a
D11	detector	350.0	-1.0	n/a	n/a	n/a	n/a
D12	detector	350.0	-1.0	n/a	n/a	n/a	n/a
D13	detector	350.0	-1.0	n/a	n/a	n/a	n/a
D14	detector	350.0	-1.0	n/a	n/a	n/a	n/a
D15	detector	350.0	-1.0	n/a	n/a	n/a	n/a
D16	detector	350.0	-1.0	n/a	n/a	n/a	n/a
D17	detector	439.0	29.0	n/a	n/a	n/a	n/a
D18	detector	469.0	0.0	n/a	n/a	n/a	n/a
D19	detector	469.0	59.0	n/a	n/a	n/a	n/a
D20	detector	499.0	29.0	n/a	n/a	n/a	n/a
D21	detector	529.0	0.0	n/a	n/a	n/a	n/a
D22	detector	529.0	59.0	n/a	
```
## sample sub-BZZ003/nirs/sub-BZZ003_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
