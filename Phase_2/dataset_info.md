# Phase 2 Dataset Information

## Dataset overview

The Phase 2 prepared dataset contains **3,230 labelled images** across three olive leaf classes. It is organized into training, validation, and test splits.

| Class | Train | Validation | Test | Total |
|---|---:|---:|---:|---:|
| Healthy | 1,490 | 165 | 166 | 1,821 |
| Aculus olearius | 298 | 45 | 45 | 388 |
| Olive peacock spot | 718 | 152 | 151 | 1,021 |
| **Total** | **2,506** | **362** | **362** | **3,230** |

## Split purpose

- **Train:** used to fit the baseline CNN. Data augmentation is applied only to this split.
- **Validation:** used during training to monitor loss and accuracy and select the best checkpoint.
- **Test:** kept separate from the Phase 2 training workflow and reserved for final evaluation in Phase 3.

## Expected folder structure

```text
dataset/
├── train/
│   ├── Healthy/
│   ├── Aculus olearius/
│   └── Olive peacock spot/
├── val/
│   ├── Healthy/
│   ├── Aculus olearius/
│   └── Olive peacock spot/
└── test/
    ├── Healthy/
    ├── Aculus olearius/
    └── Olive peacock spot/
```

## Important note

These counts describe the prepared Phase 2 archive (`olive_3classes_clean.zip`). They are not the original dataset counts reported in the Phase 1 proposal. The notebook also calculates and displays the counts from the uploaded archive when it runs; use that output to confirm the archive version before submitting a final report.
