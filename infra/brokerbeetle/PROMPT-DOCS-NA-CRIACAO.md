# Prompt: documentos na criação do processo + ritmo mais rápido

## A) Ritmo de trabalho (vale já, inclusive para o conector Kenlo em andamento)
O usuário está achando o trabalho muito lento. A partir de agora:
- Durante o desenvolvimento, rode só os testes do que mudou (unitários do módulo e o spec E2E específico). A suíte completa (typecheck, lint, unitários, integração, E2E celular e desktop) roda **uma vez**, no fim de cada entrega, em segundo plano enquanto você escreve o relatório.
- Um build e um deploy por entrega, não a cada ajuste.
- Não releia arquivos grandes inteiros: use grep e trechos. Não refaça investigação que já está no DECISIONS/FEATURES.
- Não pare para pedir confirmação do que já está no spec; decida, registre no DECISIONS e siga.
- Relatórios curtos (no máximo 15 linhas).
Ordem: termine o conector Kenlo (commit e push), depois faça a parte B.

## B) Documentos e ficha na criação do processo (WhatsApp e painel)

### B.1 Bug real (corrigir primeiro)
No WhatsApp, ao criar um processo, o assistente pediu "nome completo, CPF, e-mail, telefone". O corretor respondeu **"Posso enviar uma ficha com todos os dados?"** e o assistente gravou isso como **nome completo** ("Anotado ✅ nome completo") e pediu o CPF.
Correção:
- Validar cada campo por código antes de gravar. Nome: ao menos 2 palavras, só letras/espaços/acentos/apóstrofo/hífen, sem "?", sem números, sem palavras de comando/pergunta ("posso", "pode", "enviar", "mandar", "ficha", "documento", "pular", "cancelar", "menu"…). CPF/CNPJ com dígito verificador, e-mail e telefone com formato válido.
- Se a mensagem for pergunta ou pedido (e não o dado), responder ao pedido em vez de gravar. Para "posso enviar a ficha/os documentos?" responder: "Pode sim! Mande a ficha e os documentos (fotos ou PDF), quantos quiser. Quando terminar, escreva *pronto* que eu preencho tudo e digo o que falta."
- Sempre mostrar o que foi entendido antes de confirmar.
- Teste automatizado reproduzindo exatamente essa conversa.

### B.2 Mandar documentos/ficha em qualquer etapa de coleta de dados
Em toda etapa em que o assistente pede dados de uma pessoa (locatário PF/PJ, representante, sócio, fiador, proprietário/locador) e na criação do processo:
- A mensagem de pedido já oferece as duas formas: "Pode mandar os dados por mensagem **ou enviar a ficha e os documentos** (fotos ou PDF, vários de uma vez). Quando terminar, escreva *pronto*."
- Ao receber arquivo nessa etapa, entrar no modo de recebimento em lote da parte 2 (reaproveitar o mesmo código: fila, deduplicação, sem responder a cada arquivo), já ligado ao processo que está sendo criado (criar o processo como rascunho se ainda não existir).
- No "pronto": a IA (tarefas A e E do prompt-base) lê **todos** os arquivos e extrai os dados: nome, CPF/CNPJ, RG, data de nascimento, estado civil, profissão, nacionalidade, e-mail, telefone, endereço e CEP, renda, empresa/razão social, representante, sócios, cônjuge, imóvel do fiador (matrícula, cartório). Também valores da negociação se vierem na ficha (aluguel, condomínio, IPTU, início, prazo, vencimento, garantia).
- Preencher só campos vazios, validar por código (CPF, e-mail, telefone, datas), associar cada documento ao item do checklist e à pessoa certa, e responder num resumo curto: o que foi preenchido, o que **falta** (perguntar um por vez em seguida), conflitos e arquivos ilegíveis. Nunca sobrescrever o que já foi digitado sem perguntar.
- Ficha em **texto colado** na mensagem (como uma ficha de cadastro copiada do Word) também deve ser lida e preenchida do mesmo jeito.
- Formatos: imagem e PDF. DOCX: se der para extrair o texto com dependência leve (avalie, registre o peso no DECISIONS); senão, pedir PDF ou foto.

### B.3 Painel
No formulário "Novo processo" (e no de fiador/sócio): botão **"Preencher com ficha/documentos"** que aceita vários arquivos, analisa e preenche o formulário, mostrando o que veio da leitura automática (destaque) para a pessoa conferir antes de salvar.

### B.4 Testes e entrega
- Unitários (validação de campos, detecção de pergunta vs. dado), integração com a Evolution falsa e a IA simulada (conversa do bug, ficha em texto colado, lote de fotos na criação), E2E do painel (preencher com documentos).
- Teste com a IA real: 1 ficha fictícia em texto + 3 documentos fictícios; mostrar campos acertados e custo.
- Commit, push, FEATURES/DECISIONS e roteiro de teste no celular atualizados. Relatório curto.
