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
  - tipo de garantia (**sempre obrigatória no BrokerBeetle: a opção "Não possui" nunca é oferecida nem enviada**), mais os dados dela: fiador/caucionante cadastrado, ou valor para caução, seguro-fiança, título, cessão e conta garantia;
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

## 6. Como a IA conduz o cadastro (vale para imóvel, lead e processo/contrato)

### 6.1 Ciclo único, sempre o mesmo
1. **Monta:** pega a lista de campos (`requiredFieldsFor`) e preenche com o que já existe no cadastro, na conversa e nos documentos.
2. **Encaixa:** cada documento ou resposta nova é lido, e o que servir entra nos campos vazios.
   - Os campos e documentos ficam ligados à pessoa certa pelo CPF/CNPJ e pelo nome.
   - Divergência vira pergunta.
3. **Pergunta:** o que faltar é perguntado, **agrupado** em até 3 por mensagem. Os obrigatórios vêm primeiro; os opcionais, no fim, com "pular".
4. **Inclui:** a resposta do corretor entra nos campos, em texto, áudio ou documento, e o ciclo volta ao passo 2.
5. **Fecha:** com os obrigatórios completos, mostra o resumo, com o que vai para cada sistema e o que é opcional e ficou vazio, e pede "envia?".

Estado salvo no banco a cada passo. O corretor pode parar e voltar horas depois ("continuar o processo BB-12"), sem perder nada.

### 6.2 Escolhas do corretor (listas): perguntar com opções numeradas
Para todo campo de escolha, a IA mostra as opções numeradas do manifesto, e o corretor responde com o número, o nome ou do jeito dele (texto ou áudio). Isso vale para:
- tipo de garantia;
- tipo de contrato;
- índice de reajuste;
- forma de cobrança;
- tipo de seguro;
- estado civil;
- vínculo de emprego;
- forma de repasse;
- tipo de imóvel;
- e qualquer outra lista do manifesto.

Exemplo:
> Qual a garantia?
> 1. Fiador  2. Caução  3. Seguro-fiança  4. Título de capitalização  5. Caucionante  6. Cessão fiduciária  7. Conta garantia

- **Só aparecem as opções válidas para as integrações da conta.** Se a conta não tem Superlógica, aparecem só as do BrokerBeetle.
- A escolha **abre as perguntas da condicional.** Por exemplo, Fiador → pedir os documentos e dados do fiador; Seguro-fiança → seguradora, apólice, vigência e valor.
- Se o documento já indicar a escolha (a apólice de seguro-fiança, por exemplo), a IA **sugere e pede confirmação** ("Vi uma apólice de seguro-fiança da Porto. A garantia é seguro-fiança? 1. Sim 2. Não").
- Padrões da conta ou da conexão aparecem marcados ("Índice: 1. IGPM (padrão da imobiliária)…").

### 6.3 Papel de cada pessoa (locatário, fiador, proprietário, cônjuge, caucionante)
- Todo documento de pessoa é ligado a um **papel**. A IA deduz o papel pela conversa ("esse é o RG do fiador"), pela legenda da foto ou pela ordem do fluxo.
  - Se não der para saber, pergunta com opções numeradas: "De quem é esse RG (Maria Souza)? 1. Locatário 2. Fiador 3. Proprietário 4. Cônjuge de… 5. Outro".
- A mesma pessoa pode ter mais de um papel. O CPF é a chave: nunca cria duas pessoas com o mesmo CPF.
- Com 2 ou mais locatários, pergunta o principal e a porcentagem de cada um (soma 100).
- Estado civil casado ou união estável → pergunta se quer incluir o cônjuge, segundo a opção do checklist e a exigência do sistema integrado.

### 6.4 Arquivos: parar as mensagens falsas de "não aceito"
Hoje o assistente às vezes responde que não aceita o tipo de arquivo, e o mesmo arquivo entra certo logo depois. Isso tem de acabar.

- **Ache a causa nos logs** e corrija. Hipóteses:
  - mensagem de mídia chegando antes do download terminar;
  - `mimetype` ausente ou genérico (`application/octet-stream`) em documento enviado como arquivo;
  - legenda ou álbum processados como mensagens separadas;
  - corrida entre o lote e a resposta;
  - webhook duplicado.
- **Regra:**
  - aceitar sempre imagem (jpg/png/webp/heic), PDF, áudio e DOCX/texto;
  - detectar o tipo pelo conteúdo (assinatura do arquivo) quando o `mimetype` vier vazio ou errado;
  - tentar o download de novo (3 vezes, com espera) antes de concluir que falhou;
  - nunca mandar erro por arquivo dentro de um lote: o lote responde **uma vez**, no fim;
  - só dizer "não consigo ler esse arquivo" quando o tipo for de fato não suportado (vídeo, zip etc.) ou depois de esgotadas as tentativas. Nesse caso, dizer qual arquivo e o que fazer ("mande como foto ou PDF").
- **Teste de regressão** com: álbum de fotos, PDF enviado como documento sem `mimetype`, imagem enviada como documento, lote de 10 arquivos, webhook duplicado e download lento. Nenhum desses casos pode gerar "não aceito".

### 6.5 Testes de conversa (simulador + pipeline, IA real em lote pequeno)
1. **Processo de locação completo**, com Superlógica ativa:
   - o corretor manda RG e holerite do locatário, a proposta e os documentos do fiador misturados;
   - a IA separa por pessoa e papel, pergunta a garantia com opções (a resposta é 1, Fiador), pergunta o que falta em grupos;
   - o corretor responde metade por áudio;
   - no fim, o resumo está completo e o envio vai como Pendente no servidor falso.
2. **A mesma conversa numa conta sem integração:** só os campos do BrokerBeetle são pedidos.
3. **Documento sem papel claro:** a IA pergunta de quem é, com opções.
4. **Apólice de seguro-fiança enviada antes da pergunta da garantia:** a IA sugere seguro-fiança e pede confirmação.
5. **Parar no meio e retomar 2 horas depois** sem perder nada.

### 6.6 Roteiro passo a passo do processo de locação (WhatsApp)
O processo segue **etapas, uma de cada vez**. Em cada etapa a IA:
1. diz o que precisa;
2. espera os documentos;
3. lê e preenche;
4. pergunta só o que faltar;
5. confirma e passa para a próxima.

Em qualquer etapa o corretor pode responder **"mando depois"**. A etapa fica pendente, entra no resumo ("Faltam: documentos do proprietário") e o processo segue. Ele pode voltar a qualquer momento ("agora vou mandar os do proprietário").

1. **Locatário(s).** "Mande os documentos do locatário (RG ou CNH, comprovante de renda e de residência). Pode mandar tudo de uma vez e dizer *pronto*."
   - Lê, preenche e pergunta o que faltar (estado civil, profissão etc.).
   - Pergunta se há outro locatário (1. Sim 2. Não). Se houver, repete a etapa para ele e depois pergunta o principal e a porcentagem de cada um.
2. **Garantia: escolha com opções.**
   > Qual vai ser a garantia?
   > 1. Fiador  2. Seguro-fiança  3. Caução  4. Título de capitalização

   Aparecem só as opções aceitas pelas integrações da conta. Com a Superlógica, entram também "Caucionante", "Cessão fiduciária" e "Conta garantia", depois das principais.
   - **Fiador → é a única garantia que exige documentos.** "Mande os documentos do fiador (RG ou CNH, comprovante de renda e de residência e a matrícula do imóvel dele)." Lê, preenche e pergunta o que faltar.
     - Fiador casado → documentos do cônjuge, se a opção do checklist estiver ligada.
     - Depois pergunta se há outro fiador (1. Sim 2. Não).
   - **Seguro-fiança → sem documentos obrigatórios.** Pergunta seguradora, número da apólice, início e fim da vigência, valor e parcelas. Se o corretor mandar a apólice, a IA lê e só confirma.
   - **Caução → sem documentos obrigatórios.** Pergunta o tipo (dinheiro, veículo, imóvel, carta-fiança, outro), o valor, quem guarda (imobiliária ou proprietário) e a vigência. Comprovante opcional.
   - **Título de capitalização → sem documentos obrigatórios.** Pergunta número, valor, vigência e emissora. Comprovante opcional.
   - **Não existe opção "sem garantia"**: o processo não avança sem uma garantia escolhida. Se o corretor disser "sem garantia", a IA responde que toda locação precisa de uma e mostra as opções de novo.
3. **Dados do contrato.** Pergunta em grupos de até 3, com padrões marcados:
   - início, prazo (padrão 30 meses), aluguel (vem do imóvel; pede confirmação);
   - dia de vencimento, índice de reajuste (opções), condomínio e IPTU (já vêm do imóvel);
   - e os campos que as integrações exigirem.
   - Se a proposta ou ficha já foi enviada, a maior parte vem dela, e a IA só confirma.
4. **Proprietário (por último).**
   - Se o imóvel já tem proprietário com os dados completos, mostra e pede confirmação (1. Está certo 2. Corrigir).
   - Se não tem: "Mande os documentos do proprietário" (RG/CNH ou cartão CNPJ, mais os dados para o repasse: banco ou Pix).
5. **Resumo e envio.** Mostra o resumo por parte (locatário, garantia, contrato, proprietário), o que está pendente ("mando depois") e o que vai para cada sistema. Pergunta: "1. Enviar  2. Corrigir algo  3. Salvar e continuar depois".

**Regras da etapa:**
- **Documento fora de ordem** (o RG do fiador chega na etapa do locatário, por exemplo): a IA identifica pelo conteúdo e pela legenda, guarda na pessoa e no papel certos e avisa ("Esse parece ser do fiador, guardei para a etapa da garantia"). Na dúvida, pergunta de quem é, com opções (6.3).
- A garantia escolhida pode ser trocada depois ("mudar garantia para seguro-fiança"). Os dados da anterior ficam guardados até o envio, sem ir para os sistemas.
- Sem lembrete automático incômodo: um aviso por dia, no máximo, sobre os processos com etapas pendentes, e só se o corretor ligar essa opção.
- Teste de conversa: o roteiro inteiro com cada uma das 4 garantias, uma etapa "mando depois" retomada no fim e um documento fora de ordem.

### 6.7 Depois do resumo: aprovação pelo administrador (contas de imobiliária)
Esta seção usa a aprovação por WhatsApp que já existe (`SPEC-CARGOS-CONVERSA-CONTRATOS.md`, seção 6: aprovador verificado com ATIVAR, código curto, SIM/NÃO lido por código, desfazer, lembretes) e muda o que acontece antes e depois dela.

**Vale para contas de imobiliária.** Autônomo continua como hoje: ele mesmo gera e recebe o contrato.

1. **O corretor termina o roteiro** (proprietário por último) e escolhe "1. Enviar" no resumo.
   - O sistema valida tudo por código: obrigatórios, garantia, checklist do fiador, CPF/CNPJ.
   - **O corretor não recebe o contrato.** Recebe só: "✅ Processo BB-12 concluído, analisado e enviado ao administrador para aprovação. Aviso quando ele responder." No painel, o processo aparece como `EM_APROVACAO`.
2. **O aprovador da imobiliária** (o número cadastrado como administrador/aprovador da conta, verificado) recebe no WhatsApp o resumo do contrato com o código curto. O resumo traz:
   - imóvel (código, endereço, aluguel, condomínio, IPTU);
   - locatário(s) e fiador(es), com **nome completo, CPF/CNPJ completo, data de nascimento e renda informada**, que é o necessário para a **consulta de crédito**. Só o aprovador vê o CPF inteiro; em qualquer outro lugar e nos logs ele continua mascarado;
   - garantia e os dados dela;
   - prazo, início, vencimento e reajuste;
   - proprietário;
   - o corretor que fez e o link do processo no painel, com os documentos.
   - Termina com: "Faça a consulta de crédito e responda **SIM** para aprovar ou **NÃO** com o motivo."
3. **Aprovado (SIM):**
   - o sistema **gera o contrato automaticamente** (minuta pelo modelo da conta, por código, como já existe) e **envia o PDF ao aprovador** no WhatsApp, com o link no painel;
   - **só depois da aprovação** o processo vai para os sistemas integrados (Superlógica como contrato **Pendente**; os outros conforme o manifesto);
   - o corretor recebe só o aviso: "✅ Processo BB-12 aprovado pelo administrador", sem o arquivo do contrato;
   - status `APROVADO` → `CONTRATO`.
4. **Recusado (NÃO):**
   - se veio sem motivo, o assistente pergunta ao aprovador: "Qual o motivo da recusa? (o corretor vai receber)". Sem motivo depois de 2 horas, vai "motivo não informado";
   - o corretor recebe o **resumo do processo e o motivo**: "❌ Processo BB-12 recusado pelo administrador. Motivo: … O que fazer? 1. Corrigir e reenviar  2. Começar outro processo  3. Arquivar";
   - **1. Corrigir e reenviar:** reabre o processo com todos os dados e permite trocar a garantia, trocar o fiador, incluir outro locatário ou mudar valores, voltando à etapa escolhida do roteiro 6.6. Ao reenviar, vai de novo para o aprovador, com um **novo código** e a lista do que mudou desde a recusa;
   - **2. Começar outro:** novo processo para o mesmo imóvel, que pode reaproveitar as pessoas já cadastradas;
   - status `REPROVADO`, com o histórico de cada tentativa (motivo, data, o que mudou).
5. **Permissões:**
   - na conta de imobiliária, o arquivo do contrato fica visível só para dono, gerente e aprovador;
   - o corretor vê o status e o histórico, mas não baixa o contrato. O dono pode liberar isso na matriz de permissões, mas o padrão é bloqueado.
6. **Sem aprovador verificado:** "Enviar" fica bloqueado, com a mensagem ao corretor: "Sua imobiliária ainda não ativou o aprovador. Avise o administrador." Avise também o dono no painel.
7. **Testes:**
   - fluxo completo com a Evolution falsa: corretor envia → aprovador recebe o resumo com o CPF completo → SIM → contrato gerado e enviado só ao aprovador → envio à Superlógica falsa como Pendente → corretor avisado sem arquivo;
   - NÃO sem motivo → pergunta o motivo → corretor recebe o resumo e o motivo → corrigir e reenviar com novo código e lista de mudanças;
   - corretor tentando baixar o contrato (bloqueado);
   - conta sem aprovador;
   - conta de autônomo (fluxo antigo).
