# Atualização

Os dados são atualizados **uma vez por dia, de madrugada**, e normalmente ficam prontos antes da 1h.

1. **00h15** · começa a rotina diária.
2. **Cópia dos dados** · as tabelas do sistema da Aneps (banco da loja e das certificações) são copiadas para o ambiente de dados da Miner.
3. **Organização** · os dados copiados são tratados e organizados em tabelas de análise (inscrições, pedidos, vouchers, vendas, carteirinhas, candidatos).
4. **Power BI** · ao final, o modelo *dataset_certificacao_v2* é atualizado. Os dois relatórios passam a mostrar os dados novos na mesma hora.

!!! info "Até que hora valem os números"
    Os números mostram o sistema da Aneps como estava no momento da cópia, por volta de 00h15. O que acontecer no sistema depois disso entra na atualização do dia seguinte.

## E se a atualização falhar?

A Miner é avisada automaticamente, e o painel continua mostrando os dados da última atualização que deu certo. A data e a hora no rodapé de cada página mostram de quando são os dados.
