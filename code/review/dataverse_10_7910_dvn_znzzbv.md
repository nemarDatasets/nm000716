VERDICT: PASS

# QA review: dataverse_10_7910_dvn_znzzbv (Harvard Dataverse "Replication Data for: fNIRS RSFC in Tinnitus"), converter 4efc8a880f, no config

## Summary
The release is 18 flat Homer files `BZZ0NN.nirs`, one per participant. The paper describes 8 controls and 10 people
with tinnitus. The conversion is correct: 18/18 exact, 88 channels (44 pairs x 690/830 nm), raw intensity `d` (all
positive, 1e1-1e6 range), fs 20 Hz (one file, BZZ004, 50 Hz, true to its time vector), one subject per file with the
plain source code. Events (530 = 27 Rest + 9/9/8 Hz750/BBN/Hz8000 blocks per run) carry over exactly in the 10 files
that have markers. There is no P0/P1. Follow-ups: say what the Homer value -1 means, note the 8 runs without markers,
and consider a task label.

## Findings

### P2-1 Homer "disabled" stimulus marks (value -1) are listed as ordinary events with no explanation
- Evidence: over the 10 events.tsv files, 20 `Rest` rows have value `-1.0` (the first and last Rest of each run, e.g.
  sub-BZZ027 onsets 37.6 s and 1015.3 s); all other 510 rows have 1.0. In Homer `s`, a negative value marks a stimulus
  that was excluded in Homer (disabled). value column is kept and task-unknown_events.json describes `value` only as
  "amplitude / marker value as stored". A user filtering on trial_type will count the disabled marks as Rest blocks.
- Fix (config): `events_note`: "value -1 marks stimuli disabled in Homer in the source file (here the first and last
  Rest mark of each run, 20 rows); value 1 = active." No data change.

### P2-2 Eight recordings without markers are not stated in the README
- Evidence: events_src 0 for BZZ003, 004, 005, 014, 016, 018, 023, 028 (EVENTS_TSV_MISSING x8). The census reader
  independently finds no conditions in exactly these 8 files. Their durations (1047-1073 s) are the same as those of the
  runs with markers. README "Events" gives only the total of 530.
- Fix (config): add to `events_note`: "8 of the 18 source files have no stimulus marks (Homer s empty); their runs have no
  events.tsv." Do not guess that they are the control group: the release does not say so.

### P2-3 Task label `unknown`, although the paradigm is visible in the markers
- Evidence: gate warning "task label unknown". The markers show a block design that alternates Rest with three sounds
  (Hz750, BBN, Hz8000; 18 s spacing, 37-1015 s). The dataset title is about resting-state functional connectivity in
  tinnitus.
- Fix (config, optional): `task` `auditory` (or a label taken from the paper Methods), once someone has confirmed that the
  8 runs without markers follow the same protocol. If it stays `unknown`, that is acceptable.

### P3-4 SNIRF LengthUnit `mm` for a flat layout while coordsystem says n/a
- Evidence: metaDataTags LengthUnit `mm` (from the source SD), probe 2-D layout values (x 149-529, y -10..59, several
  optodes stacked at 350,-1 / 350,-10). coordsystem.json gives units n/a and calls them layout coordinates; README
  says the same. MNE will place these 2-D positions as if they were head coordinates.
- Fix: none needed for deposit; optional `coord_description` sentence that SNIRF LengthUnit is the source SD unit of the
  layout drawing.

### P3-5 Gates: the event count uses the converter's own reader
- Evidence: events.expected = src_stim_rows = 530 (read_homer_nirs). The independent check is that the census reader
  agrees on which 10 files have conditions and on the condition names. It has no per-file count.
- Fix: none; informational.

## Checks performed
- Read BRIEF (all addenda), packet, convert.py (selection, entities/auto:folder, Labeler), readers.py Homer path,
  dataset_text.py events/other-files text.
- Census measure3 record: 18 paths, fs, fingerprints (all distinct), conditions per file; census row (CC0-1.0, 18
  participants, paper doi:10.1371/journal.pone.0179150).
- h5py on sub-BZZ003, BZZ004, BZZ027: metaDataTags (MeasurementDate/Time `unknown`, SubjectID = plain code), data
  range (raw intensity, no negative values), time step 0.05 / 0.02 s, wavelengths [690, 830], stim groups and shapes.
- All 10 events.tsv: trial_type/value counts, onset order, onset = SNIRF stim - time[0] (time[0] = 0 here).
- dataset_description (SPDX CC0-1.0, DOI, paper link), README statements against the census row. The quoted paper
  sentence is labelled as paper text. participants.tsv: id only. This is right, because the release has no group table.
- Privacy: subject labels are the source file codes (letters + digits, no names/dates); forbidden_tokens empty;
  MeasurementDate removed.

## Not covered
- Paper Methods (task naming, whether the 8 unmarked runs are a separate protocol, group membership per code). No
  network reads were done.
- aux and procResult content (not converted; README states it).
- MNE/mne_bids load check (coordinator, R6/loadcheck).
