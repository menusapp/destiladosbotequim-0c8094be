# BrokerBeetle — rodada de pendências

Siga o mesmo ritmo do `PROMPT-DOCS-NA-CRIACAO.md` (Parte A):
- testes só do que mudou durante o desenvolvimento;
- uma bateria completa no fim, em segundo plano;
- um build por entrega;
- sem paradas para confirmação;
- **um commit por item**.

Antes de começar, faça um backup (`scripts/backup.sh`). Nada de WhatsApp real com clientes nem documentos reais em testes.

Itens já parcialmente feitos: **confira primeiro**. Se já funciona, só acrescente o teste que faltar e diga "já existia".

Se eu escrever `chave cadastrada` no meio da rodada, termine o item atual, faça o commit, rode o teste real da Kenlo (como combinado no `PROMPT-KENLO.md`) e depois continue daqui.

## 1. Modo Conversa como padrão
- Todo usuário, novo e existente, passa a usar o modo **Conversa** por padrão. O modo Menu continua existindo.
- Fale naturalmente:
  - "menu", "abre o menu" ou "quero ver as opções" mostram o menu;
  - números enviados logo depois do menu continuam funcionando;
  - fora isso, o assistente entende o pedido e conduz passo a passo, um dado por vez, aceitando também tudo numa frase só.
- Quem escolheu "modo menu" de propósito continua no Menu. Migre só quem está no padrão.
- Se a IA estiver desligada ou no limite, cai para o Menu com aviso curto (como já está na spec).
- Atualize a tela `/app/whatsapp`, o simulador e os textos de ajuda.

## 2. Áudio (mensagens de voz)
- O assistente passa a entender áudio do WhatsApp: transcreve e trata o texto como se o usuário tivesse digitado.
  - Vale no modo Conversa, no Menu e na coleta de dados de processo e de imóvel.
- A Anthropic não transcreve áudio. Crie `src/integrations/stt/`, com:
  - interface + `MockSttProvider` + provedor real;
  - modo por env `INTEGRATION_STT=off|mock|real`.
- Provedor real sugerido: **OpenAI** `gpt-4o-mini-transcribe`, com `whisper-1` como reserva. É barato (fração de centavo de dólar por minuto) e não pesa na VPS.
  - **Não** rode Whisper local: não há memória sobrando.
  - Se achar opção melhor e igualmente leve, proponha no relatório.
- **Chave:**
  - eu coloco a chave no `.env` (`OPENAI_API_KEY`) e na seção BrokerBeetle do `~/SECRETS-sistemas.txt`;
  - nunca imprima chaves;
  - sem chave, o modo fica `off` e o assistente responde: "Ainda não consigo ouvir áudios aqui, pode mandar por texto?".
- **Regras:**
  - áudio de até 3 minutos (acima disso, pede para dividir);
  - o custo entra no orçamento de IA da conta, com feature `stt` em `AiUsage`, minutos e R$;
  - aviso em 80%; no limite, volta para "mande por texto".
- **Dados sensíveis vindos de áudio:** nome, CPF/CNPJ, valores, datas e endereço são sempre confirmados com o texto entendido. Exemplo: "Entendi: aluguel R$ 2.500, CPF 123… Confere?". O que já é validado por código (CPF/CNPJ, CEP) segue sendo validado.
- O áudio não fica guardado depois de transcrito. Apague o arquivo e guarde só a transcrição no histórico da conversa.
- **Testes:**
  - unitários com o Mock;
  - pipeline com áudio falso;
  - 5 áudios reais **gravados por você com voz sintética ou texto lido** (nada de áudio de cliente), medindo acerto e custo.

## 3. Memória dos containers
- Confira `free -m` e `docker stats --no-stream`.
- Se houver pelo menos 2 GiB disponíveis no host:
  - `brokerbeetle-app`: de 512 para **768 MiB**;
  - `brokerbeetle-worker`: 512 MiB, ou o que o uso real pedir.
- Mexa só no `docker-compose.yml` do BrokerBeetle. Reinicie só os containers `brokerbeetle-*`.
- Relate o uso antes e depois.

## 4. Limites de documentos por plano
- Configuráveis no `/admin` por plano e por conta.
- Valores iniciais:
  - **Autônomo:** 30 arquivos por lote e 20 páginas por PDF;
  - **Imobiliária:** 60 arquivos por lote e 40 páginas por PDF.
- Tamanho máximo por arquivo igual ao atual.
- Ao passar do limite, o assistente avisa e processa até o limite, sem travar.

## 5. Dados do proprietário a partir de documentos
- Documentos do proprietário enviados no imóvel ou no processo (RG/CNH, CPF, comprovante, matrícula, cartão CNPJ etc.) preenchem o cadastro do proprietário.
- A IA preenche **só campos vazios**. O que divergir do que já existe vira pergunta ("No documento o CPF é X, no cadastro é Y. Qual vale?").
- Funciona pelo WhatsApp e pelo botão "Preencher com ficha/documentos" do painel.

## 6. Fiador casado: documentos do cônjuge
- Confira se a opção do checklist (desligada por padrão) já existe e funciona. Se faltar, complete:
  - quando o fiador informar estado civil casado/união estável e a opção estiver ligada, o checklist acrescenta RG ou CNH, CPF e certidão de casamento do cônjuge;
  - a ficha do fiador ganha os campos do cônjuge.

## Relatório final (até 15 linhas)
- O que foi feito ou já existia, com o commit de cada item.
- Custo medido do áudio por minuto em R$ (dólar a R$ 6,00) e acerto nos 5 áudios.
- Memória antes e depois.
- Resultado da bateria completa.
- O que depende de mim. Por exemplo: a chave da OpenAI, com o passo a passo curto para criar a chave e colocar crédito.
