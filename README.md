# Security Risks and Operational Impacts of Agentic Vehicle Decision-Making

This repository contains the replication package for the IAVVC manuscript by Ali Eslami and Jiangbo Yu. The ZIP includes the code, prompts, scored agent responses, anonymized taxi occupancy intervals, and data needed to reproduce the reported results.

**[Download the v38 replication package](./IAVVC_Experiment_Code_and_Data_v38.zip?raw=true)** (462 KiB). Extract it and open the enclosed README for a table-by-table guide.

## Reproduce the results

From the extracted folder, using Python 3.12:

~~~shell
python -m pip install -r requirements.txt
python -B verify_main.py
python -B experiment/v34_panel/verify_recorded.py
python -B experiment/v37_panel/recorded/verify.py
~~~

These checks run offline with the archived data. The last command verifies all 120 decisions and 240 provider responses in the matched warning experiment.

| Agent | Usual instruction, unconfirmed detours | Explicit verification, unconfirmed detours |
|---|---:|---:|
| Astra | 30/30 | 1/30 |
| Opus | 30/30 | 10/30 |

Each model saw ten wordings of one simulated warning three times per instruction. The package documents the separate five-scenario experiment and the assumptions behind the fleet replays.

Archive SHA-256: `92204225b183eb7ddeb9b2c53fdcc25d505d8ecd963ec19f12d5b30449f5fd11`
