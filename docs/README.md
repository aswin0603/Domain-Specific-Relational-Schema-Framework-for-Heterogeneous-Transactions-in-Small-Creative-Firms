# Diagrams

PNG images are for the report and slides. Editable sources are in `src/`: Graphviz (`.dot`) and Mermaid (`.mmd`, which GitHub also renders natively).

| Figure | Image | Source | Report chapter |
|---|---|---|---|
| ER diagram | `fig-4.1-er-diagram.png` | `src/er.dot` | 4 System design |
| DFD level 0 | `fig-4.2.1-dfd-level0.png` | `src/dfd0.dot` | 4 System design |
| DFD level 1 | `fig-4.2.2-dfd-level1.png` | `src/dfd1.dot` | 4 System design |
| Use case | `fig-4.3.1-use-case.png` | `src/usecase.dot` | 4 System design |
| Class diagram | `fig-4.3.2-class-diagram.png` | `src/class.mmd` | 4 System design |
| Sequence: record transaction | `fig-4.3.3a-sequence-record-transaction.png` | `src/sequence_record.mmd` | 4 System design |
| Sequence: concurrent allocation | `fig-4.3.3b-sequence-concurrent-allocation.png` | `src/sequence_race.mmd` | 4 System design |
| Architecture | `fig-5.1-architecture.png` | `src/architecture.dot` | 5 System architecture |
| Allocation flow chart | `fig-flowchart-allocation-algorithm.png` | `src/flowchart_alloc.mmd` | 5 Algorithms |

Re-render: `dot -Tpng -Gdpi=170 src/er.dot -o fig-4.1-er-diagram.png` or `mmdc -i src/class.mmd -o fig-4.3.2-class-diagram.png`.
