# Original model caches

No serialized models or search caches were attached. The notebook's `find_file` accepts this directory for the original `sr_s567_20.pkl`, `sr_s567_28.pkl`, `sr_s567_40.pkl`, `sr_s567_56.pkl,` and `sr_interior_28_<split_hash>.pkl` (the exact suffix is calculated from the interior split in the notebook). Obtain these original cache files from the prior run if available. Only load trusted pickle files.

 Polynomial models are fitted on execution regardless. You can inspect the archived notebook and extracted results without running either. `outputs/models.pkl` and `outputs/sr_selected.pkl` are reported as written by the notebook, but their bytes are not embedded in the supplied file and are not included here. They are not substitutes for all the search caches. No model has been retrained or serialized for this repository.
