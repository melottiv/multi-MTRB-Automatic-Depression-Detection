# multi-MTRB-Automatic-Depression-Detection

A guide for Automatic Depression Detection using Multi-MTRB, MT5 and RoBERTa.

This repository provides guidelines, resources and practical instructions for the automatic depression detection project.

## Project overview

The project aims to reproduce and/or extend the work presented in:

**"Optimizing depression detection in clinical doctor-patient interviews using a multi-instance learning framework" (Zhang et al., 2025).**

The project focuses on implementing a model inspired by the proposed **Multi-MTRB architecture**, which combines:

- **MT5:** pretrained text encoder.
- **RoBERTa:** pretrained language model.
- **Multiple Instance Learning (MIL):** framework for aggregating information from multiple instances within each interview.

Experiments will be conducted on the **DAIC-WOZ dataset**, which contains clinical doctor-patient interviews labeled as *depressed* or *non-depressed*.

Students are expected to:

- Reproduce the architecture and results described in the original paper, as faithfully as possible, or
- Explore alternative architectures and extensions, such as different pretrained encoders, pooling strategies or MIL approaches.

## Resources

- **Original paper:** Zhang et al. (2025), *Optimizing depression detection in clinical doctor-patient interviews using a multi-instance learning framework*.
- **DAIC-WOZ:** dataset for depression detection using clinical interviews.
- **MT5:** pretrained text-to-text language model.
- **RoBERTa:** pretrained language model.
- **HPC documentation:** instructions for accessing and using the university computing cluster.

## Documentation

Please refer to the [Wiki](https://github.com/melottiv/multi-MTRB-Automatic-Depression-Detection/wiki) for detailed information about:

- Project requirements and experimental design.
- DAIC-WOZ dataset preparation and preprocessing.
- MT5 and RoBERTa embedding extraction.
- Multi-MTRB architecture and MIL implementation.
- Model training and evaluation.
- Experimental extensions and statistical analysis.
- HPC access and SLURM job submission.

## General recommendations

A faithful reproduction of the original paper is a valid outcome. Extensions are encouraged, provided they are well motivated.

Every experimental choice should be justified, documented and reproducible. Results should be accompanied by appropriate evaluation metrics, statistical analyses and critical interpretation.

**Group size:** 2–3 students.
