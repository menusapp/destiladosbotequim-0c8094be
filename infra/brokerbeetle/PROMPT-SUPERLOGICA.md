# BrokerBeetle — rodada: campos guiados pelas integrações + Superlógica

## Antes de começar

Busque os dois arquivos abaixo e salve em `docs-specs/`:

```
gh api 'repos/menusapp/destiladosbotequim-0c8094be/contents/infra/brokerbeetle/SPEC-SUPERLOGICA-CAMPOS-POR-INTEGRACAO.md?ref=claude/compassionate-ramanujan-lst1p3' -H 'Accept: application/vnd.github.raw' > docs-specs/SPEC-SUPERLOGICA-CAMPOS-POR-INTEGRACAO.md
gh api 'repos/menusapp/destiladosbotequim-0c8094be/contents/infra/brokerbeetle/ref/superlogica-mapeamento-contrato.pdf?ref=claude/compassionate-ramanujan-lst1p3' -H 'Accept: application/vnd.github.raw' > docs-specs/superlogica-mapeamento-contrato.pdf
```

Leia a spec e o PDF inteiros. Se o modo teste ou o bug do áudio ainda estiverem em andamento, termine-os primeiro e faça o commit.

## Ritmo

Siga o mesmo ritmo das rodadas anteriores:
- backup antes;
- testes só do que mudou durante o desenvolvimento;
- um build por entrega;
- bateria completa uma vez no fim, em segundo plano;
- sem paradas para confirmação, exceto a do teste real da Superlógica (spec, seção 4).

Nada de WhatsApp real com clientes nem documentos reais.

## Ordem (um commit por parte)

0. **Primeiro, o bug dos arquivos** (spec 6.4): ache a causa das mensagens "não aceito" falsas, corrija e crie o teste de regressão. Isso afeta o uso real hoje.

1. **Pesquisa da API oficial da Superlógica Imobiliárias** (spec 3.1).
   - Relatório curto: base URL, autenticação, rotas, divergências com o PDF.
   - Se não houver documentação pública: o texto do e-mail ao suporte.
   - Se a documentação não aparecer, siga com as partes 2 e 3 e faça o conector sobre um servidor falso, com os nomes do PDF isolados num único arquivo de mapeamento, para trocar fácil depois.
2. **Registro de requisitos por conector** (spec 2):
   - manifestos de Apresenta e Kenlo, sem mudar o comportamento deles;
   - `requiredFieldsFor` puro e testado;
   - campos internos novos, com os sensíveis cifrados.
3. **IA guiada pelos campos (spec 2 e 6):**
   - o ciclo monta → encaixa → pergunta → inclui → fecha;
   - escolhas com opções numeradas, que abrem as condicionais (garantia, tipo de contrato, reajuste…);
   - papel de cada pessoa (locatário, fiador, proprietário, cônjuge);
   - extração da conversa, do áudio e dos documentos com o esquema montado pela lista;
   - resumo do que falta por sistema no WhatsApp e no painel;
   - botão "Preencher com documentos";
   - os 5 testes de conversa da seção 6.5.
4. **Conector Superlógica:**
   - conexão e tela com o passo a passo do token;
   - padrões da conexão (filial, conta, agente, NF, DIMOB, entrega);
   - envio pessoas → imóvel → contrato Pendente, com idempotência;
   - servidor falso e testes.
5. **Bateria completa e relatório.**

## Relatório final (até 15 linhas)

- O que foi feito, com o commit de cada parte.
- O que a API oficial confirmou e o que ficou pendente.
- Custo e acerto da IA no lote sintético.
- O passo a passo para eu criar o token no ERP.
- O que depende de mim.

Depois fique esperando `superlógica cadastrada` para o teste real.
