# Portal Aneps · Painel de Certificações

## O que é

Portal de suporte para o time da Aneps usar o painel de certificações no Power BI. Ele explica as páginas, os horários de atualização, a arquitetura, as regras de negócio e as dúvidas frequentes, e diz como pedir suporte. O conteúdo veio da documentação enviada à Aneps em 08/12/2026 (Claude Doc "Aneps · Painel de Certificações (Power BI)").

- **Cliente/área:** Aneps (projeto de BI da Miner). Pedido do Neto em 09/12/2026.
- **Projeto do painel:** `D:\Erick\EFKSolutions\Aneps\novo_dash` (ver o LEIAME de lá).

## Onde está

- **Pasta:** `D:\Erick\EFKSolutions\Aneps\portal-aneps`
- **Repositório:** https://github.com/ErickNogueira80/aneps-portal (público)
- **Site:** https://ericknogueira80.github.io/aneps-portal/ (GitHub Pages)

## Decisões

- **09/12/2026 · Custo zero:** a Aneps tem pouco recurso. Comparamos o GitHub Pages, o artefato do Claude, o SharePoint e o Notion/GitBook. Escolhemos o **GitHub Pages com MkDocs Material**: é gratuito, versionado e não depende da conta de ninguém depois de ir para a organização da Miner.
- **Site público:** o GitHub Pages só é privado no GitHub Enterprise. Por isso o portal não leva IDs técnicos (workspace, modelo, job, warehouse), e-mails das contas nem dados pessoais. As contas aparecem como "visão completa" e "consultas".
- **Migração para a Miner:** o repositório nasceu no GitHub do Erick porque ele é só colaborador na organização `miner-bi` e não pode criar repositório lá. Para migrar, um dono da `miner-bi` dá ao Erick permissão de criar repositórios (ou o torna membro), e o Erick usa *Settings › Transfer* para `miner-bi`. Depois disso, é só reativar o Pages (Settings › Pages › Source: GitHub Actions). O endereço muda para `miner-bi.github.io/aneps-portal`; dá para pôr um domínio próprio, por exemplo `aneps.minerbi.com.br`, com um CNAME no DNS da Miner.
- **09/12/2026 · Link do app, como no portal da Stars:** há um botão "Abrir o painel" fixo no menu, um botão na página inicial e a página **Relatórios**, com um cartão por relatório (Abrir no Power BI, Ver as páginas, Regras). O link fica num lugar só: `extra.app_url` no `mkdocs.yml`. Ele aponta para a raiz do app da Aneps (`apps/d15a7739-8394-4de2-b748-b1efdc6b3b34`, passado pelo Erick em 09/12/2026), sem relatório nem página no link: cada conta cai no relatório que pode ver. Um link direto para um relatório (`/reports/...`) quebraria para a conta de consultas, que não vê o relatório completo.
- **Suporte:** por enquanto, o suporte é pedido ao Erick pelos canais que a Aneps já usa. Um Microsoft Forms da Miner pode substituir isso depois.

## Como rodar

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt
.venv/Scripts/mkdocs serve      # prévia em http://127.0.0.1:8000
```

Publicar: commit e push na `main` e depois `mkdocs gh-deploy`. O comando gera o site e o envia para a branch `gh-pages`, que é a que o GitHub Pages serve.

Publicação automática: `extras/publicar.yml` é um workflow do GitHub Actions que faz o build e publica a cada push. Ele não está ativo porque o login do `gh` não tem a permissão `workflow`. Para ativar, rode `gh auth refresh -s workflow`, mova o arquivo para `.github/workflows/` e mude o Pages para *Source: GitHub Actions*. Vale fazer isso na migração para a `miner-bi`.

## Estrutura

- `mkdocs.yml`: menu, tema e cores
- `docs/*.md`: uma página por assunto (índice, relatórios, acesso, páginas, atualização, arquitetura, regras, dúvidas, suporte)
- `docs/assets/`: logo da Aneps (normal e branco), favicon e CSS com as cores da marca

## Manutenção

Mudou alguma coisa no painel (página, filtro, regra, horário)? Atualize a página correspondente no mesmo trabalho, junto com o LEIAME do `novo_dash`.

Referência de nomenclatura: Governança de Nomenclatura da Miner (v3.0), https://github.com/ErickNogueira80/miner-governanca-nomenclatura
