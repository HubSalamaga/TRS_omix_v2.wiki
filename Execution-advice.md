## Pipeline Parameters

### `--input_fasta_folder`
Specify the path to the folder **without** the leading slash.

**Example:**
```
/path/to/folder
```

### `--mode`
Define genome mode:
- `1` for circular genomes
- `0` for linear genomes

### `--length_to_extract`
This parameter will be automatically adjusted based on `--tmin` and `--tmax` to prevent overlap.

### `--cd-hit-path`
Specify the path to the `cd-hit` folder **including** the leading slash.

**Example:**
```
path/to/cd-hit/
```

### `--update_taxonomy`
Always include this flag as a precaution (only applicable in the current pre-release version).

### `--taxids_to_add_to_exceptions`, `--taxids_file`
- It is recommended to include the top-level species, especially when working with strains.
- Also, include the **taxid** for synthetic constructs that are valid for the dataset.

*(Applicable only in the current pre-release version.)*