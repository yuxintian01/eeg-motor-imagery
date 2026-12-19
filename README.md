# Motor Imagery EEG and Evoked Response Visualisation

This repository contains two independent Python examples. Use the **EEG loader** to extract motor imagery trials from BCI Competition III Dataset IVa. Use the **MNE example** to explore how auditory and visual responses change over time.

| Example | Data source | Output |
| --- | --- | --- |
| [Motor imagery loader](code/BcicompetitionIIIDatasetIVaRawTrailDataset.py) | IVa recordings and [subject labels](datasets) | A PyTorch dataset with an EEG array and a class label per trial |
| [Evoked response plots](code/visualize_evoked.py) | MNE sample recording, `sample_audvis-ave.fif` | Topographic maps, animations and joint time-series plots |

## Explore the plots

From the repository root, run these commands in a Python environment with interactive plotting support.

```bash
python -m pip install mne matplotlib numpy
python code/visualize_evoked.py
```

MNE may download its sample dataset on the first run. The first figure compares responses at **100 ms** for left and right auditory and visual stimuli. Close the figure to continue. The subsequent maps and animations use magnetometer channels from the sample recording.

## Load an EEG trial

Install the loader dependencies with `python -m pip install numpy scipy torch`.

The [datasets folder](datasets) contains labels for five subjects (`aa`, `al`, `av`, `aw`, `ay`). Obtain the corresponding **100 Hz** IVa recording separately. For subject `aa`, place `data_set_IVa_aa.mat` next to `true_labels_aa.mat`.

Run the following from the repository root in Python.

```python
import sys
from pathlib import Path

sys.path.insert(0, str(Path("code").resolve()))
from BcicompetitionIIIDatasetIVaRawTrailDataset import (
    BcicompetitionIIIDatasetIVaRawTrailDataset,
)

trials = BcicompetitionIIIDatasetIVaRawTrailDataset("datasets", subject_code="aa")
trial = trials[0]
print(trial["eeg"].shape, trial["target"])
```

Each complete trial contains 350 samples per channel. The loader converts labels to zero-based indices. Pass `selected_ch_indexes=[0, 1, 2]` to select the first three channels.

## Scope and limitations

- The plotting script reads the MNE sample directly. It does not consume the IVa loader output.
- The loader stores data as time × channels before filtering. Its current `sosfilt` call uses axis 1, which filters across channels. Review the axis before using the output for temporal frequency analysis.
- The repository covers data loading and visualisation. It contains no classifier training or accuracy benchmark.

The [visualisation script](code/visualize_evoked.py) credits the MNE-Python contributors under the BSD-3-Clause licence.
