# Prompt: conector Kenlo

Nova tarefa: conector do CRM Kenlo Imob. Leia o CLAUDE.md, o SPEC-CRM-INTEGRACOES.md e o DECISIONS.md do projeto e depois o `docs-specs/SPEC-CRM-KENLO.md` inteiro. Antes de codar, baixe a spec oficial da Kenlo (`https://kenlo-open-api-prd.kenlo.io/docs/openapi-v2-redoc.yaml`) para `docs-specs/kenlo-openapi-v2.yaml`, confira os pontos do SPEC contra ela e registre divergências no DECISIONS.

Regras:
- Faça backup antes. Não mexa no conector Apresenta além do necessário para o registro de conectores, nem em outros sistemas da VPS.
- Implemente conforme o SPEC: conexão por imobiliária (API Key + x-user-info cifrados), vínculo corretor → usuário Kenlo, catálogos por imobiliária, proprietário antes do imóvel, idempotência, fotos, leads, erros traduzidos, tela de conexão com o passo a passo e o texto para o suporte da Kenlo.
- Testes com servidor Kenlo falso (unitários, integração, E2E celular e desktop) e de isolamento entre contas e corretores.
- Teste real só quando eu cadastrar a chave pela tela (nunca peça a chave no chat e nunca imprima). Quando estiver pronto para o teste real, me avise e diga exatamente o que eu preciso pedir à Kenlo.
- Ao fim: commit, push, atualize FEATURES, DECISIONS, docs/COMO-ADICIONAR-UM-CRM.md e o roteiro de teste, e me dê um relatório curto.
