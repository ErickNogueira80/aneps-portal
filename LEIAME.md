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
- **Suporte:** por enquanto, o suporte é pedido ao Erick pelos canais que a Aneps já usa. Um Microsoft Forms da Miner pode substituir isso depois.

## Como rodar

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt
.venv/Scripts/mkdocs serve      # prévia em http://127.0.0.1:8000
```

Publicar: commit e push na `main`. O workflow `.github/workflows/publicar.yml` faz o build (`mkdocs build --strict`) e publica no Pages.

## Estrutura

- `mkdocs.yml`: menu, tema e cores
- `docs/*.md`: uma página por assunto (índice, acesso, páginas, atualização, arquitetura, regras, dúvidas, suporte)
- `docs/assets/`: logo da Aneps (normal e branco), favicon e CSS com as cores da marca

## Manutenção

Mudou alguma coisa no painel (página, filtro, regra, horário)? Atualize a página correspondente no mesmo trabalho, junto com o LEIAME do `novo_dash`.

Referência de nomenclatura: Governança de Nomenclatura da Miner (v3.0), https://github.com/ErickNogueira80/miner-governanca-nomenclatura
