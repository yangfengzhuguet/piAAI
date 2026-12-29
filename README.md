# piAAI：A protein interaction-aware framework for antibody-antigen interaction prediction
Motivation
Antibody–antigen interaction (AAI), a highly specific type of protein–protein interaction (PPI), plays a critical role in therapeutic antibody development and vaccine design. However, protein language models (pLMs) trained on single-chain protein sequences are suboptimal for AAI tasks.
Results
Here, we present piAAI, a protein interaction-aware framework for AAI prediction. piAAI focuses on the antibody complementarity-determining regions (CDRs) and framework regions (FRs), and learns antibody–antigen interaction information by quantifying differences in amino acid (AA) physicochemical properties between antibody CDR and FR sequences and antigen sequences. The results demonstrate that piAAI outperformed existing computational methods across multiple AAI-related tasks, including binding, neutralization effects, half-maximal inhibitory concentration (IC50), and binding affinity prediction. Notably, cross-virus experiments on HIV and SARS-CoV-2 further provided proof-of-principle evidence for AAI prediction by piAAI with limited supervised samples. In addition, we also observed that the antibody heavy-chain CDR3 (CDR-H3) exhibits high length diversity and unique AA positional distribution compared with other CDRs. Specifically, the flanking positions of CDR-H3 are relatively conserved and enriched with opposite-charge amino acids, aspartic acid (D) and arginine (R), respectively. Meanwhile, piAAI can also capture the impact of AA mutations within CDR-H3 on AAI predictions. Finally, the computational screening experiment of candidate antibodies targeting interleukin-15 (IL-15) suggested that piAAI may serve as a useful tool for antibody screening.
![image](https://github.com/yangfengzhuguet/piAAI/blob/main/workflow.jpg)
# CDRs and FRs are annotated according to the IMGT numbering scheme.
We use the intelligent antibody computational platform AbSeek (https://abseek.icyagen.com/) to divide CDRs and FRs.  
# Run piAAI for binding prediction
Simply run:  
```
A simple runnable example is provided in the Train_Test.ipynb file for binding prediction. The binding prediction sample contains the data, pre-trained models, and results for binding prediction.
```
# contact
Yongxian Fan (yongxian.fan@gmail.com)  
Xiaoyong Pan (2008xypan@sjtu.edu.cn)
