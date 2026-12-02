# Security labs

Notes and experiments from controlled security exercises. These are learning materials, not tools intended for use against third-party systems.

The [lab index](RESEARCH_INDEX.md) links to individual write-ups and related background notes.

## Responsible use

Work only within the scope of an authorized lab. Do not publish credentials, flags, private target information or course materials that are restricted by the instructor. Existing coursework should be reviewed against the relevant publication rules before redistribution.

## Provenance and reproducibility

This public collection was extracted from the `challenges/` directory of [the original learning portfolio](https://github.com/ziaye111/cybersecurity-Computer-science-/tree/main/challenges) at source commit `32cf1a7`. Relevant Git history, original author metadata and existing files are retained. The source repository remains intact; extraction changes commit hashes.

The material covers controlled binary-exploitation, cryptography, network and smart-contract exercises. Existing lab binaries are retained as artifacts and were not executed during portfolio review. Read the write-ups before considering a local lab reproduction; they are not deployment instructions.

### Known incomplete artifact

`crypto_ecb/exploit.py` contains a literal shell placeholder rather than a Python implementation. The write-up references `local_ecb_recover.py`, which is not present. This original artifact is preserved honestly and excluded from syntax-check CI; the remaining Python scripts pass compilation. There is no claim that the ECB exercise is reproducible from this repository alone.

CI performs static Python compilation of the available scripts only. It does not execute exploits or establish challenge success. Use only in an explicitly authorized local or course lab. Existing source attributions and applicable third-party/course rights remain in force.
