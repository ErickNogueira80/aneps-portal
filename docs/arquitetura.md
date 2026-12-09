# Arquitetura

Os dados saem do sistema da Aneps, passam pelo ambiente de dados da Miner e chegam a **um único modelo** no Power BI, que alimenta os dois relatórios.

```mermaid
flowchart LR
  A["Sistema da Aneps<br/>loja e certificações"] -->|"cópia diária às 00h15"| B["Ambiente de dados da Miner<br/>tratamento e tabelas de análise"]
  B --> C["Modelo no Power BI<br/>dataset_certificacao_v2"]
  C --> D["[cert] - Certificação<br/>9 páginas"]
  C --> E["[cert] - Certificação Consultas<br/>8 páginas, sem Financeiro"]
```

Como os dois relatórios leem o mesmo modelo, um número é sempre igual nos dois. Uma mudança no modelo, como um indicador novo ou uma regra de contagem, vale para os dois ao mesmo tempo.
