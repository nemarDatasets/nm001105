[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001105-blue)](https://doi.org/10.82901/nemar.nm001105)

# Electromyographic typing gesture classification dataset for neurotechnological human-machine interfaces

## Overview

16-channel bilateral forearm surface EMG recordings (2000 Hz, Intan RHD2000 + C3313 bipolar headstage, 10-500 Hz hardware bandpass) collected across two separate days from 19 healthy adult participants (5 male, 14 female, 31 +/- 7 years) performing a 26-letter QWERTY keypress typing task.

Eight bipolar gel electrode pairs were placed around each forearm starting at the extensor carpi radialis (clockwise on the right arm, counterclockwise on the left arm), with a ground electrode on the right wrist styloid process.

For BIDS continuity, chronological `.rhd` trial recordings within each `(participant, session)` are concatenated into one continuous BDF session file with exact trial segment boundaries (`onset`, `duration`, `trial_type`) and synchronization alignment metrics from `LAG_TIMINGS.csv` / `Warnings.csv` preserved in `*_events.tsv`. Original keylogger text files containing local host paths were excluded.

## Ethics

The protocol was approved by the University Health Network Research Ethics Board (21-6137), and all participants provided written informed consent for study procedures and public release of de-identified data.

## References

- Eby J, Beutel M, Koivisto D, Achituve I, Fetaya E, Zariffa J (2025). Scientific Data 12, 440. https://doi.org/10.1038/s41597-025-04763-w
- Scholars Portal Dataverse: https://doi.org/10.5683/SP3/KV65VI

## Citation and contact

Jonathan Eby, Moshe Beutel, David Koivisto, Idan Achituve, Ethan Fetaya, José Zariffa. "Electromyographic typing gesture classification dataset for neurotechnological human-machine interfaces". https://doi.org/10.5683/sp3/kv65vi. This deposit is a signal-identical BIDS conversion of that release.

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The protocol was approved by the University Health Network Research Ethics Board (21-6137). Participants were recruited via study advertisements, and all provided written informed consent for the study procedures as well as for inclusion of the de-identified data in a public repository.

## At a glance

- 19 participant(s); 2 session(s); task(s): typing.
