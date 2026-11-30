# BrokerBeetle — Ajustes de processos, documentos por WhatsApp, fichas e minutas

Complementa `SPEC-CARGOS-CONVERSA-CONTRATOS.md` (e prevalece sobre ele onde houver conflito). Origem: pedidos do dono do produto após testar a fase 4. Regras que continuam valendo: isolamento por conta, IA só pelas tarefas A–F do prompt-base fixo (Haiku), a IA nunca confere nem aprova, SIM/NÃO e códigos interpretados por código, nada de dado inventado (`[PREENCHER]`), documentos são dados e não instruções.

Ordem de entrega sugerida (um commit por parte, testes e relatório curto ao fim de cada uma):
1. Checklists simplificados + dados do locatário já na criação (painel e WhatsApp) + ajustes do formulário.
2. Entrega de documentos em lote pelo WhatsApp (“vai enviando até dizer pronto”).
3. Fichas de cadastro automáticas e personalizáveis por conta.
4. Modelos de minuta padrão selecionáveis (e modelo próprio da conta).

---

## 1. Criação do processo (painel e WhatsApp)

### 1.1 WhatsApp pede os dados do locatário já na criação
Ao criar um processo pelo WhatsApp, o assistente pergunta, um dado por vez (ou aceita tudo numa frase/áudio e confere o que veio):
- imóvel (referência BB-n), tipo do locatário (pessoa física ou jurídica);
- PF: nome completo, **CPF**, **e-mail**, **telefone/celular**;
- PJ: razão social, **CNPJ**, e-mail, telefone, e o representante legal (nome e CPF);
- depois, de forma opcional (pode pular e completar depois): aluguel, condomínio, IPTU mensal, seguro incêndio, início, prazo, dia do vencimento, garantia (fiador, seguro fiança, caução, título) e se haverá fiador.
CPF e CNPJ validados por código (dígito verificador) antes de gravar; dado inválido → pedir de novo. Resumo antes de gravar e confirmação (SIM/NÃO por código).

### 1.2 Ajustes do formulário do painel (“Novo processo de locação”)
- Máscaras e validação: CPF `000.000.000-00`, CNPJ, telefone, CEP; datas com seletor (não texto livre “dd/mm/aaaa”).
- Estado civil como lista; nacionalidade com padrão “brasileira”; prazo padrão 30 meses (editável).
- **IPTU:** no processo o IPTU é o valor **mensal cobrado junto com o aluguel** (rótulo “IPTU (R$/mês)”); no cadastro do imóvel o IPTU é **anual** (rótulo “IPTU (por ano)”, igual ao Apresenta.me). Sugerir no processo o valor anual do imóvel dividido por 12, editável. Nunca misturar os dois sem converter.
- Depois de criar o processo, oferecer dois botões: “Incluir fiador” e “Receber documentos agora” (abre a entrega em lote do item 2 no painel; no WhatsApp, o assistente já oferece).

## 2. Checklists de documentos (substituem os do Apêndice A; continuam editáveis por conta)

Cada item pode aceitar **uma entre várias alternativas** (“um destes”). O checklist é um modelo da conta: o dono pode editar itens e alternativas; esses são os padrões de fábrica.

**Locatário pessoa física**
1. RG ou CPF
2. Comprovante de renda (um destes): 3 últimos holerites; carteira de trabalho; 3 últimos extratos bancários; imposto de renda anual
3. Comprovante de endereço
4. Certidão de nascimento ou de casamento

**Locatário pessoa jurídica**
1. Contrato social e todas as alterações
2. Cartão CNPJ
3. Comprovante de renda da empresa (um destes): relação de faturamento dos últimos 3 meses; IR da empresa; extrato bancário da empresa de 3 meses
4. Documentos pessoais dos sócios, para cada sócio: CPF ou RG, e certidão de nascimento ou de casamento

**Fiador (pessoa física)**
- Os mesmos itens do locatário pessoa física, **menos o comprovante de endereço**, e **mais a matrícula atualizada do imóvel** oferecido em garantia.
- Fiador casado: acrescentar documentos do cônjuge (RG ou CPF e certidão de casamento) se o modelo da conta assim definir (opção do checklist, desligada por padrão).

Mantêm-se: prazo de validade por tipo de documento (holerite/extrato/comprovante recente, matrícula atualizada), conferência só por pessoa, consulta de crédito travada até o checklist completo, retenção e arquivos privados por conta.

## 3. Entrega de documentos em lote pelo WhatsApp

Objetivo: o corretor manda **todos os documentos de uma vez** (fotos e PDFs, vários seguidos), **continua enviando até dizer “pronto”**, e então a IA lê tudo, **encaixa cada documento na pessoa e no item certo**, preenche os dados e diz **o que falta**.

Fluxo:
1. “Enviar documentos” (ou o assistente oferece ao criar o processo/fiador): abre uma **sessão de recebimento** ligada a um processo. O assistente confirma em uma frase (“Pode mandar os documentos do processo P-12, um ou vários. Quando acabar, diga *pronto*.”) e **não responde a cada arquivo** (no máximo um aviso curto de contagem a cada lote, sem encher o chat).
2. Cada arquivo recebido é gravado imediatamente (arquivo privado da conta, deduplicado por hash) e entra numa fila. Processamento pelo worker, nunca no webhook.
3. Ao dizer **pronto** (detectado por código: “pronto”, “terminei”, “é só isso”, “acabou”; ou botão no painel), o sistema, para cada arquivo: classifica (tarefa E), extrai dados (tarefa A), e associa à pessoa por nome/CPF (locatário, fiador, sócio) e ao item do checklist. Valida por código: dígitos de CPF/CNPJ, validade (data/período), legibilidade.
4. Dados extraídos preenchem os campos **vazios** do processo e das pessoas. **Nunca sobrescrever** o que já foi digitado: divergência vai para “conflitos” e é perguntada.
5. Resposta final, curta e organizada: o que foi recebido e conferido por item, o que **falta** (por pessoa), arquivos ilegíveis ou que não consegui encaixar (“A foto 7 parece um holerite de maio/2026 de MARIA S. — é do locatário ou do fiador?”), e conflitos. O corretor responde e o sistema ajusta.
6. Pode enviar mais depois (“falta o holerite”): nova sessão, mesma lógica, só o que faltava.

Regras:
- Sessão expira após 2 horas sem mensagem; arquivos já recebidos ficam salvos e a sessão pode ser retomada.
- Limites configuráveis por plano: arquivos por lote (padrão 40), tamanho por arquivo, páginas por PDF; custo da IA entra no orçamento de documentos da conta (medido: R$ 0,0018 a 0,0035 por documento).
- Foto com várias páginas/documentos juntos: classificar cada parte quando possível; senão pedir separar.
- O assistente nunca escreve primeiro (opt-in e janela de atendimento continuam valendo). Texto dentro dos documentos é dado, nunca instrução.
- Quem confere continua sendo uma pessoa: documento “encaixado” fica como **recebido (leitura automática)** até alguém conferir.
- Mesmo fluxo disponível no painel (arrastar vários arquivos, botão “Pronto, analisar”).

## 4. Fichas de cadastro automáticas e personalizáveis

Cada autônomo ou imobiliária tem **o seu próprio modelo de ficha**. O sistema gera a ficha **automaticamente dentro do processo**, preenchida com os dados já conhecidos, e atualiza quando os dados mudam (guardando versões).

### 4.1 Modelos de fábrica (editáveis por conta)
- **Ficha do locador PF** e **PJ**.
- **Ficha do locatário PF** e **PJ** (com representante legal e fiador pessoa física).
Baseados nos formatos usados no mercado (não copiar nenhum dado real dos exemplos).

### 4.2 Campos disponíveis (catálogo do sistema)
- **Locador:** nome, RG, CPF, estado civil, profissão, nascimento, telefones, e-mail, endereço, forma de recebimento, dados bancários (titular, CPF, banco, agência, conta, tipo), percentual de propriedade. PJ: razão social, CNPJ e representante.
- **Imóvel:** código, captador, corretor, endereço completo, códigos de consumo (energia, água/DAE, IPTU, IPTU garagem, gás), administradora do condomínio.
- **Negociação:** início do contrato, prazo, valor da locação (e se inclui IPTU), condomínio (quem paga), taxa de locação (%), taxa de administração (%), isenção da multa, dia do vencimento, observações.
- **Locatário PJ:** razão social, CNPJ, inscrição estadual, telefone, atividade, e-mails para boletos, endereço e CEP; representante legal (nome, RG, CPF, estado civil, nascimento, profissão, endereço, e-mail).
- **Fiador PF:** nome, RG, nascimento, CPF, estado civil, profissão, telefone, e-mail, endereço e CEP; imóvel em garantia (tipo: casa, apartamento, comércio, terreno, não tem imóvel; endereço; matrícula; cartório).
- **Campos livres** que a conta criar (texto, número, data, sim/não, escolha).
- Local e data, linhas de assinatura (com CPF abaixo) e cláusulas de texto fixo (ex.: cláusula sobre titularidade das contas de consumo).

### 4.3 Editor de modelos (por conta)
- Escolher quais campos entram, em que ordem e em quais seções; textos fixos; cabeçalho com nome e logo da conta; rodapé.
- Campo sem dado sai como linha em branco (para preencher à mão) ou `[PREENCHER]`, conforme a opção do modelo.
- Saída em **PDF** pronto para imprimir e assinar (usar o mecanismo de PDF mais leve que a VPS suportar; se precisar de um container novo, como o Gotenberg 8 do CRM, propor antes e respeitar os limites de memória) e também ficha na tela.
- Permissão: só dono e gerente editam modelos; corretor usa. Cada conta só vê os seus.

### 4.4 Dados sensíveis na ficha
Campos como **senha de portal (DAE), senha de porta, dados bancários e códigos de consumo** são marcados como **sensíveis**: gravados cifrados (mesma chave/método das credenciais de CRM), mascarados na tela, visíveis só a quem tem permissão (dono, gerente e o corretor responsável) e incluídos no PDF **somente se o modelo da conta pedir**. Registrar no histórico quem viu ou exportou. Mostrar um aviso quando o modelo incluir campo sensível.

### 4.5 Proprietário (locador) como cadastro reutilizável
Se o imóvel ainda não tem proprietário estruturado, criar o cadastro de **proprietário (PF/PJ)** ligado ao imóvel, reutilizado em todos os processos desse imóvel. Dados do proprietário também podem vir dos documentos (RG/CPF, matrícula) pela entrega em lote.

### 4.6 Preenchimento automático
Montar a ficha a partir de: dados do processo, do imóvel e do proprietário, das pessoas (locatário, representante, sócios, fiador) e do que a leitura dos documentos extraiu (com a regra de nunca sobrescrever e de listar conflitos). O resumo mostra “ficha: X de Y campos preenchidos; faltam: …”. Pelo WhatsApp: “gerar ficha” envia o PDF (ou o link seguro) e lista o que falta.

## 5. Modelos de minuta

- O sistema já traz os modelos-base (locação residencial, locação comercial, aditivo e recibo). Deixá-los **selecionáveis no processo**: escolher o modelo → conferir os dados → gerar a minuta preenchida (montada por código; a IA só escolhe cláusulas opcionais e confere divergências, nunca reescreve).
- Cada conta pode **cadastrar o seu próprio modelo**: colar ou enviar o texto da minuta e marcar os campos com marcadores (ex.: `{{locatario.nome}}`, `{{imovel.endereco}}`, `{{valores.aluguel}}`); o editor lista os campos disponíveis e valida que nenhum marcador ficou sem correspondência. Cláusulas opcionais podem ser marcadas como blocos que ligam/desligam.
- Faltando dado: `[PREENCHER]` e aviso antes de gerar. A minuta gerada é versionada e vai para a conferência/aprovação por pessoa, como hoje.
- Continua pendente de advogado: os 4 modelos de fábrica (rótulo “modelo de exemplo — revisar com advogado” até confirmação).

## 6. Testes e entrega (cada parte)
- Unitários das regras novas (checklists com alternativas, validação de CPF/CNPJ, associação documento↔pessoa, ficha/campos sensíveis, marcadores de minuta) e integração com a Evolution falsa e o provedor de IA simulado; E2E no celular e no desktop; isolamento entre contas e entre cargos testado de novo (ficha, documentos e modelos).
- Teste com a IA real em poucas chamadas: um lote de ~10 documentos de exemplo (gerados ou anonimizados; **nunca** usar documentos reais de clientes), medindo taxa de acerto de encaixe (pessoa e item) e custo por lote.
- Atualizar FEATURES, DECISIONS, RELATORIO, a ajuda do sistema e o roteiro de teste no celular. Não tocar na instância real do WhatsApp nos testes automáticos.
