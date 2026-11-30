# Prompt da rodada de ajustes (BrokerBeetle)

Nova rodada de ajustes. Leia primeiro o CLAUDE.md, o SPEC-BROKERBEETLE.md, o SPEC-CARGOS-CONVERSA-CONTRATOS.md e o DECISIONS.md do projeto, e depois o `docs-specs/SPEC-AJUSTES-PROCESSOS.md` inteiro. Implemente na ordem das 4 partes do final do título (1 checklists e dados na criação; 2 documentos em lote pelo WhatsApp; 3 fichas; 4 minutas). Onde esse arquivo conflitar com o spec anterior, ele prevalece.

Regras desta rodada:
- Faça backup (banco e uploads) antes de começar.
- Um commit por parte, com testes (unitários, integração com Evolution falsa e IA simulada, E2E celular e desktop) e um relatório curto ao fim de cada uma antes de passar para a próxima.
- Não toque na instância real do WhatsApp nos testes, nem em outros sistemas da VPS.
- Mantenha o isolamento por conta e por cargo; teste de novo o acesso cruzado em fichas, documentos e modelos.
- Dados sensíveis (senhas, dados bancários) cifrados como o spec manda. Nunca use documentos reais de clientes nos testes; gere exemplos fictícios.
- Se precisar de um container novo (por exemplo, motor de PDF), proponha antes com o consumo de memória: a VPS tem folga, mas cada container novo tem limite definido.
- Teste com a IA real só um lote pequeno (cerca de 10 documentos fictícios) e mostre taxa de acerto e custo.
- Ao fim, atualize FEATURES, DECISIONS, RELATORIO, a ajuda e o roteiro de teste no celular, faça commit e push, e diga o que depende do usuário.
