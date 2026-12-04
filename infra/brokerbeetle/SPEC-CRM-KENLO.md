# BrokerBeetle — Conector Kenlo Imob (Kenlo Open API v2)

Complementa `SPEC-CRM-INTEGRACOES.md` (arquitetura de conectores, `CrmConnection`, `CrmSyncItem`, isolamento por conta). O conector Apresenta.me continua como está; este arquivo acrescenta o **Kenlo** como segundo conector real.

Fonte: documentação oficial lida em 04/12/2026 em `https://kenlo-open-api-prd.kenlo.io/docs/v2.html` (spec OpenAPI 3.1 em `https://kenlo-open-api-prd.kenlo.io/docs/openapi-v2-redoc.yaml`). **Antes de codar, baixe a spec de novo e confira**: se algo aqui divergir dela, a spec vence e a divergência vai para o `DECISIONS.md`.

---

## 1. Fatos da API (o que muda em relação ao Apresenta)

| Item | Kenlo Open API v2 |
|---|---|
| Base URL | `https://imob-api.kenlo-open.com` (rotas `/v2/...`; a v1 ainda existe, **não usar**) |
| Saúde | `GET /v2/health` (sem autenticação) |
| Autenticação | dois headers em toda chamada: `X-API-Key` (chave emitida pela Kenlo, tratar como senha) e `x-user-info` (Base64 de um JSON com a imobiliária e o usuário; entregue pronto pelo Marketplace Kenlo). Não há OAuth. |
| Conteúdo do `x-user-info` | `{"email":"...","id_imob":"12345","id_user":7788,"id_profile":1}`. Aceita também `agencyId/userId/profileId` ou `agency_id/user_id/profile_id`. `userId` e `profileId` são obrigatórios nas rotas de **Leads**. Pode ser montado com o `userId`/`profileId` de `GET /v2/agents` (a doc diz que funciona igual ao do Marketplace). |
| Quem pode ter chave | **Só imobiliárias no plano K2** (ou parceiros homologados pelo "Integre Conosco"). Existe **período gratuito** com dados pessoais mascarados, teto de registros e sem webhook. Existe **chave de teste** que grava só na imobiliária de demonstração. |
| Consentimentos (LGPD) | configurados pela imobiliária no **Marketplace Kenlo**. Sem o consentimento a rota responde `403 CONSENT_REQUIRED` (ou omite campos). Ver seção 3. |
| Limite de requisições | por contrato, **janela de 1 hora**; `429` com `Retry-After` e `retryAfter`. Backoff exponencial. |
| Idempotência | header `Idempotency-Key` (janela de 24 h) honrado em `POST /v2/properties` e em todas as escritas de Leads. Mesma chave com corpo diferente → `409 IDEMPOTENCY_CONFLICT`. Reenvio com a mesma chave devolve o já criado com `Idempotent-Replay: true`. |
| Prazo | escritas: 60 s no gateway. **`504` não quer dizer que falhou** (criar imóvel com endereço em texto leva ~15 s). Reenviar com a **mesma** `Idempotency-Key`. |
| Rastreio | mandar `x-tracking-id` (UUID v4) e guardar; erros voltam com `correlationId`. |
| Erros | envelope `{ code, message, details[], correlationId }`. 4xx é permanente (exceto 429); 502/503 transitórios. `404` também para recurso de outra agência. |
| Paginação | `page` (1…), `pageSize` (máx. 100; em `/v2/agents` máx. 200); resposta `{ data, pagination }`. |
| Leitura de imóvel por id | **não existe** (`GET /v2/properties/{id}` = 405). Reler pela busca `GET /v2/properties` filtrando pela referência devolvida, ~30 s depois, ou pelo anúncio em `GET /v2/listings`. |
| Webhooks | só plano K2, registrados pelo time Kenlo no onboarding (eventos `property.*`, `lead.*`; assinatura `x-kenlo-signature` HMAC-SHA256 ou v2 com timestamp). **Fora do escopo desta entrega**; deixar anotado como próximo passo. |
| Contato técnico | `integracao@kenlo.io` |

## 2. Modelo de credenciais no BrokerBeetle

Diferente do Apresenta (um token por corretor), a Kenlo emite **uma chave por imobiliária**. Então:

1. **Conexão da conta** (`CrmConnection`, conector `kenlo`): campos `apiKey` (secreto) e `userInfo` (secreto, Base64), cifrados como os do Apresenta. Quem informa: o dono ou o gerente da imobiliária no BrokerBeetle (ou o autônomo que tenha K2).
2. **Vínculo corretor → usuário Kenlo**: depois de conectar, o sistema chama `GET /v2/agents` (consentimento `broker_data_consent`) e mostra a lista; o dono/gerente liga cada usuário do BrokerBeetle ao `userId`/`profileId` dele na Kenlo (com sugestão automática por e-mail). Guardar em `config.agents` da conexão.
3. **Ao enviar**, usar o `x-user-info` **do corretor dono do item** (montado com `agencyId` da conexão + `userId`/`profileId` vinculados) e `responsibleUserId` no lead. Sem vínculo, o envio fica bloqueado com mensagem clara ("Vincule seu usuário Kenlo em Configurações → CRM"). **Nunca** enviar item de um corretor com o usuário de outro.
4. Validar no teste real se o imóvel criado com o `x-user-info` do corretor fica com ele como captador. O `POST /v2/properties` **não tem campo de corretor/captador**; se não ficar, registrar a limitação no `DECISIONS.md` e mostrar no painel.

`testConnection`: `GET /v2/health`, depois `GET /v2/properties/catalog/types` (valida chave e imobiliária) e `GET /v2/agents`; mostrar o nome da imobiliária/usuário e a **lista de consentimentos que faltam** (descobertos pelas respostas 403), com o texto do que pedir no Marketplace.

## 3. Consentimentos necessários (a imobiliária liga no Marketplace Kenlo)

| Consentimento | Para quê no BrokerBeetle | Obrigatório? |
|---|---|---|
| `add_property_consent` | criar imóvel | sim |
| `update_property_consent` | atualizar imóvel e inativar | sim |
| `customer_data_consent` | buscar o proprietário já cadastrado (evitar duplicar) | sim |
| `broker_data_consent` | listar corretores para o vínculo | sim |
| `lead_update_status_consent` | criar lead/atendimento | sim |
| `lead_get_status_consent` | reler o lead e mostrar o status | recomendado |
| `owner_data_consent`, `price_consent`, `address_consent` | reler o imóvel completo para conferência | recomendado |
| `delete_property_consent` | "excluir também no CRM" | opcional; sem ele, a exclusão no Kenlo vira **inativação** (`PATCH statusId` = Inativo) |
| `no_watermark_consent` | ler fotos sem marca d'água | opcional |

## 4. Envio de imóvel (ordem obrigatória)

1. **Catálogos da imobiliária** (cache por conexão, 24 h; os catálogos são **por imobiliária**): `GET /v2/properties/catalog/types`, `.../purposes` (ou `.../usages`), `.../type-purposes` (pares aceitos), `.../statuses`, `.../iptu-payment-conditions`. Mapear o tipo do BrokerBeetle (apartamento, casa, terreno, sala…) para `typeId` por nome normalizado; a "finalidade" da Kenlo (`purposeId`) é o **uso** (Residencial, Comercial…), não venda/locação. Combinação tipo × uso inválida → erro claro antes de enviar. Tabela de mapeamento editável em `config` se o nome não bater.
2. **Proprietário** (`ownerId` é obrigatório e não dá para criar junto): procurar em `GET /v2/customers` por CPF/telefone/nome; se não achar, `POST /v2/customers` com `name`, `personType` (1 PF, 2 PJ), `cpf`/`cnpj` se houver, `phone`, `email`, `role: "owner"` e `mediaId`. Guardar o `ownerId` no proprietário do BrokerBeetle por conexão (não recriar). Sem nome do proprietário → bloquear com "Informe o proprietário para enviar à Kenlo".
3. **`mediaId`** (origem do cliente, obrigatório na criação de cliente): não há catálogo na API. Na conexão, campo `config.mediaId` preenchido pelo dono (pedir à Kenlo/Marketplace o id de uma origem "BrokerBeetle"); se a API aceitar sem ele, registrar.
4. **`POST /v2/properties`** com `Idempotency-Key` estável (ex.: `bb-<accountId>-<propertyId>-<payloadHash>`), corpo:
   - obrigatórios: `typeId`, `purposeId`, `ownerId`, `address`, `price` (pode ser `{}`);
   - `address` em texto: `street`, `number` (sempre obrigatório), `complement`, `neighborhood`, `city`, `state`, `postalCode`, `country: "Brasil"` (nome, nunca "BR"); **não** enviar `unparsedAddress` (400). Guardar `streetId`/`commercialNeighborhoodId` se a releitura os trouxer, para os próximos envios da mesma rua ficarem rápidos;
   - `price`: `saleValue`, `rentalValue`, `condoFee`, `iptuValue`, `iptuPaymentConditionId` (valores em **reais**, convertidos dos centavos só no envio). IPTU: o BrokerBeetle guarda o **anual**; confirmar no teste real se `iptuValue` é anual ou mensal (com a condição de pagamento correspondente) e registrar no `DECISIONS.md`;
   - `alternativeReference`: a referência `BB-n` (até 15 caracteres) — é o único campo para o nosso código (`propertyCode` é **descartado sem erro**);
   - `title`, `description` (obrigatória para publicar no site), `area` (`totalArea`, `usableArea`), `detail` (`bedrooms`, `suites`, `bathrooms`, `garages`);
   - **atenção:** a criação aceita e descarta sem erro chaves desconhecidas. Testar com o esquema e conferir `warnings` da resposta.
5. Resposta: guardar `id` (número) e `reference` em `CrmSyncItem.remoteId`/config. Em `504`: reenviar com a **mesma** chave; se ainda incerto, buscar por `alternativeReference`/referência antes de qualquer novo `POST`.
6. **Fotos**: `POST /v2/properties/{id}/media` em `multipart/form-data`, `type=photo`, `file` JPEG/PNG **até 5 MB** (reduzir antes, como já fazemos), `order`, `featured=true` na capa, `visible=true`. Uma por vez, respeitando o limite. Guardar `mediaId` de cada foto para não reenviar.
7. **Atualização**: `PATCH /v2/properties/{id}` para preço/status/campos simples (no PATCH, `detail` aceita só os sete campos documentados); `PUT` para substituir. **Inativar**: `PATCH` com o `statusId` de "Inativo". **Excluir**: `DELETE` só com `delete_property_consent`.
8. **Conferência**: ~30 s depois, `GET /v2/properties` filtrando pela referência para confirmar e mostrar no painel.

## 5. Envio de lead

`POST /v2/leads` com `Idempotency-Key`, `x-user-info` do corretor e corpo:
- `client`: `name`, `phone`, `email`, `document` (CPF/CNPJ) — ao menos um;
- `operationId`: 1 = locação, 2 = venda, 0 = indefinido (do interesse do lead);
- `responsibleUserId`: o `userId` Kenlo do corretor;
- `properties`: ids Kenlo dos imóveis de interesse que já foram enviados;
- `observation`: resumo do interesse (texto), `mediaId` (origem);
- o atendimento nasce em `WITHOUT_ATTENDANCE`; mover etapa (`POST /v2/leads/{id}/stage`) só se o corretor pedir.
Exige `lead_update_status_consent`. Leitura do status (`GET /v2/leads/{id}`) exige `lead_get_status_consent`.
Excluir lead no CRM = **arquivar** (`POST /v2/leads/{id}/archive`).

## 6. Erros traduzidos (mensagens ao corretor)

| Resposta | Mensagem |
|---|---|
| 401 `UNAUTHORIZED` | "A chave da Kenlo foi recusada. Confira a API Key e o x-user-info em Configurações → CRM." |
| 403 `CONSENT_REQUIRED` | "A imobiliária precisa liberar a permissão *X* no Marketplace Kenlo." (nome do consentimento pela rota) |
| 403 `FORBIDDEN_AGENCY` | "Esta chave não tem acesso a esta imobiliária na Kenlo." |
| 400 `VALIDATION_ERROR` | "A Kenlo pediu: <campos de `details` em português>." |
| 422 `BUSINESS_RULE_VIOLATION` | mensagem da Kenlo + campo |
| 409 `IDEMPOTENCY_CONFLICT` | tratar internamente (gerar nova chave só se o conteúdo mudou) |
| 429 | aguardar `Retry-After` e tentar de novo (fila), sem erro ao corretor |
| 502/503/504 | nova tentativa automática com a mesma chave |
Guardar sempre `correlationId` e a resposta bruta (sem chaves) no registro do envio.

## 7. Tela de conexão (o passo a passo que o usuário vê)

Em Configurações → CRM → Kenlo, com textos em português:
1. "A sua imobiliária precisa estar no **plano K2** da Kenlo (ou ter a chave de teste fornecida pela Kenlo)."
2. "No **Marketplace Kenlo**, ative a integração e copie a **API Key** e o **x-user-info**." Botão "Texto para enviar ao suporte da Kenlo" (pede: chave da API Open v2, x-user-info, os consentimentos da seção 3 e o id de origem `mediaId` para "BrokerBeetle").
3. Colar os dois valores (campos secretos, nunca mostrados depois) e o `mediaId`.
4. "Testar conexão": mostra imobiliária, corretores encontrados e consentimentos que faltam.
5. Vincular cada corretor ao usuário Kenlo dele.
6. Opções: envio automático de imóveis/leads (desligado por padrão), enviar atualizações.

## 8. Testes

- Servidor Kenlo **falso** (como o do Apresenta) cobrindo: catálogos, cliente/proprietário, criação de imóvel (incluindo chave desconhecida descartada, 504 seguido de replay idempotente, 429 com `Retry-After`), mídia (limite 5 MB), lead, consentimento ausente (403), inativação/arquivamento.
- Isolamento: conta A nunca usa a conexão nem o vínculo de corretor da B; corretor sem vínculo não envia.
- **Teste real** só com a chave fornecida pelo usuário (ou a chave de teste da Kenlo, que grava só na imobiliária de demonstração): health → catálogos → agents → 1 proprietário + 1 imóvel com título "TESTE BrokerBeetle — apagar" e 1 foto → releitura → 1 lead de teste → limpeza (excluir ou inativar o imóvel e arquivar o lead). Mostrar o que foi criado e removido. **Nunca imprimir a API Key nem o x-user-info.**
- Atualizar `docs/COMO-ADICIONAR-UM-CRM.md`, FEATURES, DECISIONS (incluindo o que o teste real confirmou: captador, IPTU, `mediaId`) e o roteiro de teste no celular.
