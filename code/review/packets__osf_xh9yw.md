# Review packet: osf_xh9yw

- cid: osf:xh9yw | family: snirf | census format: nirs; nirx; snirf | device: NIRx | licence: CC-BY-4.0 | census hours 18.79 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/osf_xh9yw/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids (commit f39c2bb7ec)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids/configs/osf_xh9yw.json

## Gate report
```json
{
 "id": "osf_xh9yw",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 2553,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1760,
   "warning:JSON_KEY_RECOMMENDED": 793
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 88,
  "ok": 88,
  "data_exact": 88,
  "n_times_ok": 88,
  "time_equal": 88,
  "mne_ok": 88
 },
 "events": {
  "expected": 706,
  "tsv": 706,
  "src_stim_rows": 706,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 534,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 534,
 "bytes": 459673402,
 "subjects": 88,
 "hours": 18.788,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 88, 'nirs': 88, 'nirx': 88, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 88; ok 88; fail 0; subjects 88 (census measured unknown); hours 18.788; subject rules {'bids': 88}
- errors: 0
- first and last recordings (of 88):
  - {"bids": "sub-p001/nirs/sub-p001_task-prototypeevaluation_nirs.snirf", "n_times_src": 6432, "n_times_out": 6432, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 632.291, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 52}}
  - {"bids": "sub-p002/nirs/sub-p002_task-prototypeevaluation_nirs.snirf", "n_times_src": 7620, "n_times_out": 7620, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 749.076, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 52}}
  - {"bids": "sub-p003/nirs/sub-p003_task-prototypeevaluation_nirs.snirf", "n_times_src": 8504, "n_times_out": 8504, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 835.977, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 52}}
  - {"bids": "sub-p087/nirs/sub-p087_task-prototypeevaluation_nirs.snirf", "n_times_src": 9281, "n_times_out": 9281, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 912.359, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 52}}
  - {"bids": "sub-p088/nirs/sub-p088_task-prototypeevaluation_nirs.snirf", "n_times_src": 7016, "n_times_out": 7016, "n_ch_src": 52, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 689.701, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 52}}
- aggregates over recordings: {'data_exact': 88, 'time_equal': 88, 'mne_ok': 88, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 88, 'events_from_snirf_stim': 88}

## Tree (top level + first subject; tree total 534 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-p001
- sub-p002
- sub-p003
- sub-p004
- sub-p005
- sub-p006
- sub-p007
- sub-p008
- sub-p009
- sub-p010
- sub-p011
- sub-p012
- sub-p013
- sub-p014
- sub-p015
- sub-p016
- sub-p017
- sub-p018
- sub-p019
- sub-p020

## dataset_description.json
```
{
  "Name": "The 21st Century Prototyping Affordance study (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Dybvik, Henrikke",
    "Snider, Chris"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17605/osf.io/xh9yw",
    "https://osf.io/xh9yw",
    "https://doi.org/10.1038/s41598-025-23557-z"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "f39c2bb7ec",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17605/osf.io/xh9yw",
      "URL": "https://osf.io/xh9yw"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1038/s41598-025-23557-z)."
}

```
## participants.tsv
```
participant_id
sub-p001
sub-p002
sub-p003
sub-p004
sub-p005
sub-p006
sub-p007
sub-p008
sub-p009
sub-p010
sub-p011
sub-p012
sub-p013
sub-p014
sub-p015
sub-p016
sub-p017
sub-p018
sub-p019
sub-p020
sub-p021
sub-p022
sub-p023
sub-p024
sub-p025
sub-p026
sub-p027
sub-p028
sub-p029
sub-p030
sub-p031
sub-p032
sub-p033
sub-p034
sub-p035
sub-p036
sub-p037
sub-p038
sub-p039
sub-p040
sub-p041
sub-p042
sub-p043
sub-p044
sub-p045
sub-p046
sub-p047
sub-p048
sub-p049
sub-p050
sub-p051
sub-p052
sub-p053
sub-p054
sub-p055
sub-p056
sub-p057
sub-p058
sub-p059
sub-p060
sub-p061
sub-p062
sub-p063
sub-p064
sub-p065
sub-p066
sub-p067
sub-p068
sub-p069
sub-p070
sub-p071
sub-p072
sub-p073
sub-p074
sub-p075
sub-p076
sub-p077
sub-p078
sub-p079
sub-p080
sub-p081
sub-p082
sub-p083
sub-p084
sub-p085
sub-p086
sub-p087
sub-p088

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
# The 21st Century Prototyping Affordance study (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

The 'right' arrow button is currently used to skip routines in this

## Source

- Repository: osf (osf:xh9yw)
- Dataset DOI: https://doi.org/10.17605/osf.io/xh9yw
- URL: https://osf.io/xh9yw
- Creators (repository metadata): Dybvik, Henrikke; Snider, Chris
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1038/s41598-025-23557-z (Users evaluating physical, virtual, and mixed reality prototypes exhibit differential DLPFC brain activity) [paper link (confirmed, reverse)]

## Contents of this copy

- Recordings converted: 88 of 88 selected (snirf files in the release); subjects: 88; total duration: 18.788 h.
- fNIRS recording files found by the census, by format: {'snirf': 88, 'nirs': 88, 'nirx': 88}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 89, 'nirs': 88, 'wl1': 88, 'wl2': 88, 'roh': 88, 'acc': 88, 'hdr': 88, 'tri': 88, 'mat': 88, 'png': 4, 'psyexp': 1, 'glb': 1, 'bin': 1, 'gltf': 1, 'jpeg': 1}. They stay available from the source repository.
- PsychoPy survey logs (data/psychopy_data, keyed by the source participant codes, which this copy replaces by p### labels), the PsychoPy experiment and the 3-D drill model remain available from the source repository.
- Tasks (BIDS task labels): prototypeevaluation.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2); raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 4576}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 88 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Participants were screened prior to participation, and only participated if they fit the following inclusion criteria: Participant sample: Based on the conventi"

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 88 of 88 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 706 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census: 1; 2; 3.

## Known gaps

- event durations (10 s for every marker) are the values stored by the NIRx SNIRF export; the meaning of trigger codes 1-3 is not documented in the release.
- one run lasts about twice the median (1474 s) and carries 10 instead of 8 markers; its participant code has two PsychoPy logs in the release, which suggests a restarted session within one recording.


```
## sample sub-p001/nirs/sub-p001_task-prototypeevaluation_nirs.json
```
{
  "TaskName": "prototypeevaluation",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 52,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 14,
  "RecordingDuration": 632.291,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH"
}

```
## sample sub-p001/nirs/sub-p001_task-prototypeevaluation_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D7 760	NIRSCWAMPLITUDE	S1	D7	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D2 760	NIRSCWAMPLITUDE	S2	D2	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D8 760	NIRSCWAMPLITUDE	S2	D8	760.0	n/a	good
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S3_D9 760	NIRSCWAMPLITUDE	S3	D9	760.0	n/a	good
S4_D2 760	NIRSCWAMPLITUDE	S4	D2	760.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D10 760	NIRSCWAMPLITUDE	S4	D10	760.0	n/a	good
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D11 760	NIRSCWAMPLITUDE	S5	D11	760.0	n/a	good
S6_D4 760	NIRSCWAMPLITUDE	S6	D4	760.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.0	n/a	good
S6_D12 760	NIRSCWAMPLITUDE	S6	D12	760.0	n/a	good
S7_D4 760	NIRSCWAMPLITUDE	S7	D4	760.0	n/a	good
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	n/a	good
S7_D13 760	NIRSCWAMPLITUDE	S7	D13	760.0	n/a	good
S8_D5 760	NIRSCWAMPLITUDE	S8	D5	760.0	n/a	good
S8_D6 760	NIRSCWAMPLITUDE	S8	D6	760.0	n/a	good
S8_D14 760	NIRSCWAMPLITUDE	S8	D14	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S1_D7 850	NIRSCWAMPLITUDE	S1	D7	850.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D2 850	NIRSCWAMPLIT
```
## sample sub-p001/nirs/sub-p001_task-prototypeevaluation_events.tsv
```
onset	duration	trial_type	value
69.992448	10.0	3	1.0
92.110848	10.0	1	1.0
187.858944	10.0	1	1.0
193.265664	10.0	3	1.0
215.384064	10.0	2	1.0
256.966656	10.0	2	1.0
262.47168	10.0	3	1.0
284.59008	10.0	3	1.0

```
## sample sub-p001/nirs/sub-p001_optodes.tsv
```
name	type	x	y	z
S1	source	-35.609	78.819	16.092
S2	source	-51.83	55.753	37.164
S3	source	-77.435	19.001	18.879
S4	source	-35.971	27.644	77.821
S5	source	35.272	78.97	16.408
S6	source	51.167	56.349	37.498
S7	source	76.997	20.379	19.465
S8	source	35.174	28.261	77.967
D1	detector	-64.987	49.59	10.244
D2	detector	-29.48	60.438	57.351
D3	detector	-63.1	23.879	52.682
D4	detector	64.38	50.37	10.803
D5	detector	28.847	60.759	57.469
D6	detector	62.315	24.986	53.08
D7	detector	-28.4722	82.2517	16.4206
D8	detector	-45.913	62.1303	37.3623
D9	detector	-75.2966	25.9292	18.8678
D10	detector	-30.0378	33.1012	78.1636
D11	detector	41.3345	74.7939	16.8732
D12	detector	56.1541	50.5048	37.0738
D13	detector	79.0486	13.0443	19.8343
D14	detector	39.6773	22.3044	78.0889

```
## sample sub-p001/nirs/sub-p001_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
