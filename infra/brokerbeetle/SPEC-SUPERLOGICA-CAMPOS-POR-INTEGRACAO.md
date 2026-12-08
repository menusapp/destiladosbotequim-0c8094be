# BrokerBeetle — Campos guiados pelas integrações da conta + conector Superlógica Imobiliárias

Complementa `SPEC-CRM-INTEGRACOES.md`, `SPEC-CRM-KENLO.md` e `SPEC-AJUSTES-PROCESSOS.md`. Referência dos campos da Superlógica: `ref/superlogica-mapeamento-contrato.pdf`. Esse PDF tem 20 páginas e foi levantado na tela web, com 231 campos. Copie-o para `docs-specs/` e leia antes de codar.

## 1. Ideia central

Hoje a IA coleta um conjunto fixo de dados. Agora, **antes de cadastrar imóvel, lead, pessoa ou contrato/processo**, o sistema olha **quais integrações a conta tem ativas**. Exemplos: Apresenta, Kenlo, Superlógica, nenhuma ou várias.

A partir disso:
1. Monta a **lista de campos que esses sistemas exigem ou aceitam** para aquela entidade.
2. Faz a IA **caçar exatamente esses campos**:
   - na conversa (texto e áudio);
   - nos documentos enviados (fotos, PDF, ficha colada);
   - nos cadastros que já existem no BrokerBeetle.
3. Pergunta ao corretor **só o que faltar e for obrigatório**. O opcional ela preenche quando o documento trouxer.
4. No fim, mostra a conferência por sistema. Exemplo: "Pronto para enviar à Superlógica. Faltam: dia de vencimento".

Conta sem integração: segue como hoje, com os campos do BrokerBeetle.

## 2. Registro de requisitos por conector (genérico, vale para todos)

- Cada conector em `src/integrations/crm/<nome>/` passa a exportar um **manifesto de campos** (`fieldManifest`):
  - por entidade: `property`, `person` (proprietário/locatário/fiador/cônjuge), `lead`, `contract`;
  - e, para cada campo:
    - chave interna do BrokerBeetle (`rentCents`, `owner.cpf`…);
    - campo no destino (`VL_ALUGUEL_CON`…);
    - obrigatório (sempre, condicional com regra, ou opcional);
    - tipo e opções (listas com os valores aceitos);
    - formato (dd/mm/aaaa, 1.512,05, 5,00);
    - documentos de onde costuma vir.
- **Campo interno novo:** se o destino pede algo que o BrokerBeetle ainda não guarda (código de água, matrícula, renda, vínculo de emprego, dados bancários e Pix do proprietário, campos do cônjuge…), crie o campo interno de forma genérica e reutilizável. Os sensíveis (dados bancários, renda, documentos) vão cifrados, como os da ficha.
  - **Nada de coluna com nome da Superlógica.**
- `requiredFieldsFor(accountId, entity, context)`:
  - une os manifestos das integrações ativas da conta;
  - resolve as condicionais (ex.: garantia = Fiador → fiador obrigatório);
  - devolve a lista do que falta, considerando o que já existe.
  - É **função pura em `src/domain/`**, com testes.
- **A IA recebe essa lista no prompt de extração**, em vez de uma lista fixa. Ela usa um esquema de saída montado a partir da lista. Cuidado com o limite de parâmetros com união/`anyOf` da Anthropic, que já quebrou duas vezes: use o mesmo truque do `text-v3`, com valores vazios convertidos por código. Se a lista for grande, divida em chamadas por entidade.
- A IA só preenche **campos vazios**. Quando há divergência, pergunta.
- **Validação por código:** CPF/CNPJ, CEP, datas, percentuais que somam 100 entre locatários, opções de lista.
- **Painel:** em imóvel, lead e processo, um bloco "Dados para os sistemas integrados" com:
  - o que falta por sistema (selo Apresenta, Kenlo, Superlógica);
  - o botão "Preencher com documentos".
- **WhatsApp:** depois de cada documento ou resposta, um resumo curto do que falta. "Pronto" ou "envia" só dispara o envio quando os obrigatórios estão completos. Se faltar algo, ele lista o que falta.
- Apresenta e Kenlo ganham o manifesto deles a partir do que já está implementado, sem mudar o comportamento.

## 3. Conector Superlógica Imobiliárias

### 3.1 Credenciais e API

- O PDF mapeou os endpoints **da tela web** (`apps.superlogica.net/imobiliaria/api/{pessoas,imoveis,contratos}/put`, com sessão do navegador).
  - **Não use sessão de navegador nem login e senha do usuário.**
  - Use a **API oficial com token**.
- O padrão da Superlógica, documentado no produto Condomínios e provavelmente igual no Imobiliárias, é:
  - headers `app_token` + `access_token`;
  - os tokens são criados dentro do ERP, no menu do usuário → Integrações/API → Aplicações → "Novo App Token";
  - o token herda as permissões do usuário que o criou.
- **Antes de codar:**
  - pesquise a documentação oficial da API do Superlógica Imobiliárias: base URL, rotas de pessoas, imóveis e contratos, nomes de campo, formato (JSON ou form-urlencoded) e limites;
  - confira se os nomes de campo do PDF valem na API oficial. O PDF avisa que podem ser diferentes;
  - o que divergir vai para o `DECISIONS.md`, e a documentação oficial vence;
  - se não achar a documentação pública, escreva o texto do e-mail ao suporte da Superlógica pedindo a documentação e o acesso de API, e me entregue.
- `CrmConnection` com o conector `superlogica`: `appToken` e `accessToken` cifrados (AES-256-GCM, `CRM_SECRET_KEY`), como Kenlo e Apresenta.
- `testConnection`: uma leitura simples, como listar imóveis ou pessoas com 1 item, para mostrar o nome da imobiliária.
- Tela de conexão: passo a passo de onde criar o token no ERP, no mesmo estilo da Kenlo.

### 3.2 Ordem de envio (o contrato só aceita IDs que já existem)

1. **Pessoas:** para cada CPF/CNPJ (proprietário, locatários, fiadores/caucionantes), buscar na Superlógica.
   - Se não existir, criar com o papel certo: locatário, proprietário/beneficiário ou fiador.
   - Guardar o ID externo em `CrmSyncItem`/mapeamento por conta.
   - Nunca duplicar: buscar por CPF/CNPJ antes de criar.
2. **Imóvel:** buscar por código, identificador ou endereço+CEP.
   - Se não existir, criar já ligado ao proprietário.
   - Guardar o ID.
3. **Contrato** com os IDs de cima e os campos das etapas 1 a 8.
4. **Conferência** no WhatsApp e no painel: resumo, link e o que ficou faltando.

### 3.3 Regras do contrato (do PDF)

- **Mínimo obrigatório** (PDF p. 2–3):
  - imóvel; tipo do contrato (padrão Residencial);
  - pelo menos 1 locatário (com 2 ou mais: fração somando 100 e o principal);
  - tipo de garantia (pode ser "Não possui"), mais os dados dela: fiador/caucionante cadastrado, ou valor para caução, seguro-fiança, título, cessão e conta garantia;
  - início; prazo em meses ou data de fim; aluguel; dia de vencimento;
  - índice de reajuste (IGPM, IPCA, INPC, INCC ou Padrão); taxa de administração; dias para o repasse (padrão 3);
  - situação.
- **Situação padrão = Pendente** (`FL_CONTRATOPENDENTE=1`). Não gera cobrança. O corretor ativa no ERP depois de conferir. O BrokerBeetle nunca cria contrato como Ativo sozinho.
- **Mês de reajuste:** calcular a partir do mês de início, se a API exigir.
- **Idempotência:** gravar o ID do processo do BrokerBeetle em `ID_IDENTIFICADORIMPORTACAO_CON` e checar antes de criar.
- **Seguro incêndio:** só envie quando o tipo do imóvel aceita. Sem os dados, "seguir sem seguro".
- **Valores lidos dos documentos sempre vão explícitos.** Não dependa do pré-preenchimento que o ERP faz ao escolher o imóvel.
- **Formatos:** datas dd/mm/aaaa, moeda 1.512,05, percentual 5,00. Converta a partir de centavos e pontos-base só no conector.
- **Campos que normalmente não estão em documento:**
  - filial, conta bancária de cobrança, agente comercial, forma de entrega do boleto, NF, DIMOB e endereço de cobrança;
  - vêm de **padrões da conexão**, que o dono configura uma vez na tela da Superlógica, lidos da própria API quando possível (listas de filiais, contas e usuários);
  - se não houver padrão, a IA pergunta uma vez e oferece "usar sempre".
- **Tipos de imóvel:** mapear os tipos do BrokerBeetle para a lista aceita (PDF p. 17).
- **Mapa documento → campos** (PDF p. 18–19) entra no prompt de documentos: RG/CNH, CPF, certidão de casamento, comprovante, holerite/IR/INSS, cartão CNPJ/contrato social, matrícula, IPTU, contas de consumo, boleto de condomínio, contrato de administração, ficha/proposta, apólices, minuta.

### 3.4 Imóvel e lead

- **Imóvel:** os obrigatórios da Superlógica são aluguel, tipo, CEP, endereço, bairro, cidade, UF e proprietário. Os demais (códigos de água, energia e gás, matrícula, IPTU, área, condomínio) vêm dos documentos quando houver.
- **Lead:** a Superlógica Imobiliárias é ERP de administração, não de leads. Se a API oficial não tiver leads, o manifesto de lead dela fica vazio, e isso entra no `DECISIONS.md`.

## 4. Segurança e isolamento

- Tudo por `accountId`. Os tokens nunca aparecem em log, tela ou relatório.
- **Teste real:**
  - só depois que eu escrever `superlógica cadastrada` (eu crio o token no ERP e colo na tela);
  - usar dados fictícios: pessoas "TESTE BrokerBeetle — apagar", com CPF de teste válido, e imóvel de teste;
  - o contrato sempre **Pendente**.
  - **Antes** de criar, confira se a API permite excluir ou inativar.
  - Se não permitir, **pare e me pergunte** antes de criar qualquer coisa real. É o ERP de uma imobiliária em produção.
- Testes com um servidor Superlógica falso, como o da Kenlo:
  - ordem pessoas → imóvel → contrato;
  - não duplicar pessoa;
  - idempotência;
  - condicionais de garantia e seguro;
  - formatos;
  - erro traduzido.

## 5. Testes do registro de campos

- Unitários de `requiredFieldsFor`:
  - conta sem integração;
  - só Kenlo;
  - só Superlógica;
  - Kenlo + Superlógica;
  - condicionais de garantia, de 2 locatários e de PJ.
- Pipeline com documentos sintéticos (nada de documento real): RG fictício, holerite fictício, proposta fictícia. A IA deve preencher exatamente os campos que a Superlógica pede e perguntar só o que falta.
- Lote pequeno com a IA real para medir custo e acerto.
