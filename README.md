# IBBC – Bash Scripting and Git Exercises

Practical exercises for Introduction to Bioinformatics and Computational Biology (2026/2027).

This repository contains Bash scripts developed during TP7, TP8a, and TP8b, together with the Git exercises from TP10. The final Scripting Evaluation is maintained separately in the [IBBC Scripting Evaluation repository](https://github.com/drluongtuandung/IBBC_Scripting_Evaluation).

## Repository Structure

| Directory | Contents |
|---|---|
| `TP7_Bash_basics/` | Scripts 1–17: introductory Bash exercises |
| `TP8a_Bash_scripting/` | Scripts 18–30: Bash scripting exercises |
| `TP8b_Bash_scripting/` | Scripts 31–36: further Bash exercises |
| `Project_ibbc/` | Small example files used by the exercises |

The repository root also contains `samples.txt` and `samplelist2.txt`, used by scripts that read sample lists.

The root-level `script31.sh`, `script32.sh`, and `script33.sh` were used for the TP10 Git exercises. Their commit history demonstrates modifications, branching, and merging. The TP8b directory retains separate copies of these exercises.

## Requirements

- Bash
- Standard Unix command-line utilities
- `tar` for the FASTA compression exercise

The introductory Bash exercises were developed on macOS. The final Scripting Evaluation was tested separately on the Loki Linux cluster.

## Running the Bash Exercises

Clone the repository:

```bash
git clone https://github.com/drluongtuandung/IBBC_scripts_2026.git
cd IBBC_scripts_2026
```

Examples:

```bash
bash TP7_Bash_basics/script14.sh
bash TP7_Bash_basics/script17.sh
bash TP8a_Bash_scripting/script22.sh
bash TP8a_Bash_scripting/script23.sh
bash TP8b_Bash_scripting/script35.sh
```

Some scripts check whether files exist, including files intentionally absent from the example dataset.

Other scripts create directories, files, or compressed archives. Review their contents before running them.

## Example Data

`Project_ibbc/1_raw_data/` contains two small illustrative FASTA files and an example text file.

`Project_ibbc/2_metadata/` contains an example metadata text file.

These are teaching examples, not real sequencing datasets.

## Scripting Evaluation

The original fastp-based evaluation was an initial implementation. It has been superseded by a validated three-script workflow using FastQC, Trimmomatic, and MultiQC:

1. `evaluation1.sh`: automated project directory creation.
2. `evaluation2_workflow.sh`: manifest-driven paired-end quality control and preprocessing, with interactive default/custom parameters, batch mode, dry-run validation, and execution logs.
3. `evaluation3_qc_summary.sh`: automated comparison of run parameters, read retention, sequence lengths, and FastQC module status, including read-count consistency checks.

The final implementation was tested on a small demonstration dataset on Loki, with a separate 101-sample-ID dry run. This dry run reused the demonstration FASTQ pair and was not a benchmark on 101 independent biological samples.

The current evaluation source and its documentation are available in the [IBBC Scripting Evaluation repository](https://github.com/drluongtuandung/IBBC_Scripting_Evaluation). The previous fastp-based implementation remains available in this repository's Git history; it is no longer part of the current coursework tree.

## Notes

- Scripts are retained as individual coursework exercises.
- Some exercises intentionally test missing files.
- Syntax validation does not guarantee successful execution in every environment.
- The original exercise scripts are preserved separately from this repository.
