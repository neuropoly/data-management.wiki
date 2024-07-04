~~~
Convention:
purpose-study-animal-anatomy-contrast

when it is default, don't mention it.

Fields:
- animal = {human, dog, cat, rat, mouse, ...}, default=human
- pathology = {hc, ms, dcm, tumor, ...} default=None (hc: healthy control, ms: multiple sclerosis, dcm: degenerative cervical myelopathy)
- study/site = {canproco, leipzig, ...}  Study associated with the dataset
- anatomy = {sc, brainstem, brain, foot, ...}, default=sc
- field strength = {3t, 7t, ...}, default=3t
- contrast = {t1, t2, t2star, dwi, psir, stir, sem, tem, oi, ...}, default=None

Examples:
- ms-basel-mp2rage
- hc-spinegeneric
~~~
