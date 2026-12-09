# BrokerBeetle: auditoria geral (o que foi pedido × o que está feito e funcionando)

Objetivo: conferir se **tudo** o que foi pedido nas specs está implementado, funcionando em produção e testado. Primeiro **audite e relate**. Corrija só o que for pequeno e seguro, um commit por correção. O que for grande vira lista para eu decidir.

## Fontes do que foi pedido (todas em `docs-specs/`)
- `SPEC-BROKERBEETLE.md`, `SPEC-CRM-INTEGRACOES.md`, `SPEC-CARGOS-CONVERSA-CONTRATOS.md`, `SPEC-AJUSTES-PROCESSOS.md`, `SPEC-CRM-KENLO.md`, `SPEC-SUPERLOGICA-CAMPOS-POR-INTEGRACAO.md` (seções 1 a 6.7);
- prompts: `PROMPT-RODADA-AJUSTES.md`, `PROMPT-DOCS-NA-CRIACAO.md`, `PROMPT-KENLO.md`, `PROMPT-PENDENCIAS.md`, `PROMPT-SUPERLOGICA.md`;
- os pedidos soltos da conversa:
  - IA de texto do cadastro de imóvel;
  - áudio pelo whisper local;
  - modo teste com tudo liberado;
  - bug do áudio que voltou ao menu e perdeu os dados;
  - bug das mensagens falsas de "arquivo não aceito";
  - IPTU anual;
  - correção do Apresenta.

Se algum arquivo estiver desatualizado em `docs-specs/`, baixe de novo do repositório (o mesmo `gh api` de sempre).

## Como auditar
1. Monte a **tabela requisito por requisito**, com estas colunas:
   - spec e seção;
   - requisito em uma linha;
   - status: FEITO e testado / FEITO sem teste / PARCIAL / NÃO FEITO / FEITO mas quebrado;
   - onde está (arquivo e commit);
   - teste que cobre.
   Salve em `AUDITORIA.md` no repositório.
2. **Produção:**
   - containers saudáveis, memória e CPU (app, worker, whisper), logs das últimas 48 h (erros, IA com falha, fila parada, webhooks com erro);
   - `AiUsage` (custo e falhas por feature);
   - modo teste ligado e com tetos;
   - backup recente existe.
3. **WhatsApp pelo simulador** (nada de número real de cliente):
   - conversa natural e menu, áudio, cadastro de imóvel com fotos, lead;
   - processo de locação no roteiro 6.6 (as 4 garantias, "mando depois", documento fora de ordem);
   - aprovação 6.7 (SIM, NÃO com motivo, corrigir e reenviar);
   - envio aos CRMs nos servidores falsos (Apresenta, Kenlo, Superlógica).
4. **Isolamento:** tente ler e alterar dados de outra conta pelas rotas, actions e WhatsApp. Tudo tem de falhar.
5. **Bateria completa:** unitários, integração e E2E desktop e celular, uma vez, em segundo plano.

## Relatório (até 25 linhas)
- Quantos requisitos FEITO / PARCIAL / NÃO FEITO / quebrado.
- Os quebrados e os parciais mais importantes, em ordem de gravidade.
- O que você corrigiu agora (commits).
- O que depende de mim (chaves, Kenlo, Superlógica, aprovador, advogado, preços).
- O resultado da bateria.
