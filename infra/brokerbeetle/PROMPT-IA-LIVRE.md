# BrokerBeetle: IA livre no WhatsApp (entender qualquer mensagem, texto ou áudio)

## O problema (produção, hoje)
Mandei um áudio: "quero fazer um processo para locação". A transcrição veio certa, mas a resposta foi:

> "Não encontrei nada disso referente aos seus imóveis, digite outra coisa ou digite menu."

Ou seja, a mensagem caiu na **busca de imóveis por palavra-chave**, e não na IA.

Hoje a IA ainda não "entende" o pedido; ela cai em caminhos fixos.

## O que eu quero
**Toda mensagem** (texto ou áudio transcrito), em qualquer momento, passa pela **IA**. A IA pensa no que o corretor quer, escolhe o que fazer entre as funções que o BrokerBeetle tem e conduz a conversa naturalmente.

O menu numerado continua existindo, mas como atalho. Nunca é o caminho obrigatório.

**Exemplos que têm de funcionar:**
1. "quero fazer um processo para locação" → inicia o roteiro do processo (spec 6.6) e já pergunta de qual imóvel e começa pelo locatário.
2. "quero cadastrar um imóvel" → inicia o cadastro de imóvel. Se a mesma mensagem já trouxer dados ("apartamento 2 quartos no Centro, 2.500"), já preenche.
3. "boa tarde, encontrei um lead aqui, ele quer um apartamento de 2 quartos até 3 mil no Centro, o nome dele é Thiago, telefone tal"
   → a IA entende que há um lead com interesse e **pergunta**: "Quer que eu cadastre o Thiago como lead, procure imóveis para ele, ou os dois?"
   → "pode cadastrar e me mostra um imóvel que tenha a ver" → **faz as duas coisas**: cadastra o lead com o interesse e devolve os imóveis compatíveis da conta (ou diz com naturalidade que não há nenhum e oferece avisar quando entrar).
4. "oi" / "bom dia" → responde e pergunta como ajudar, sem despejar o menu inteiro.
5. "muda o preço do BB-12 pra 2.800" → faz, ou confirma antes se a política mandar.
6. No meio de um fluxo (ex.: o processo esperando os documentos do locatário), "ah, antes cadastra um lead aqui…" → a IA percebe que é **outro pedido**:
   - atende o lead;
   - depois retoma: "Voltando ao processo BB-12: faltam os documentos do locatário".
   - Já uma resposta que é dado do fluxo atual ("o nome dele é João") continua no fluxo.

## Como fazer
- **Agente com ferramentas** (tool use da API da Anthropic). As ferramentas são as funções que já existem, sem duplicar regra:
  - `cadastrar_imovel`, `adicionar_fotos`, `buscar_imoveis` (com filtros: tipo, quartos, faixa de preço, bairro, finalidade), `alterar_status_preco`;
  - `criar_lead` (com interesse), `buscar_imoveis_para_lead`;
  - `agenda`, `enviar_crm`, `resumo_do_dia`;
  - `processos` (iniciar, continuar, status, mandar documento), `ajuda` e `menu`.
  - A IA pode chamar **mais de uma ferramenta** na mesma vez (lead + busca).
  - As ferramentas aplicam as permissões do cargo e o isolamento por conta (`fc.ctx`), como já está.
- **Escritas pedem confirmação curta** quando faltar certeza ("Cadastro o Thiago como lead com interesse em apto 2 quartos até R$ 3.000 no Centro? 1. Sim 2. Corrigir"). Leituras não precisam.
- **Ambíguo → a IA pergunta, nunca chuta.** Proibido responder "não encontrei nada disso" para pedido que não é busca.
  - A busca por palavra-chave só roda quando a IA decide que é busca.
  - Quando a IA estiver desligada ou no limite, o fallback é o menu, com a mensagem guardada para retomar.
- **Estado da conversa salvo** (fluxo atual, etapa, pedidos pendentes). A IA recebe o estado em cada turno e decide se a mensagem continua o fluxo ou é pedido novo.
- **Contexto curto** por conta de custo: estado + últimas ~10 mensagens + resumo. Prompt de sistema fixo e cacheado.
- **Modelo:**
  - comece com `claude-haiku-5-5`;
  - na API 5.5, `tool_choice` forçado (`any`/`tool`) dá erro 400: use `auto` e instruções no prompt;
  - cuidado com o limite de parâmetros com união nos esquemas das ferramentas (já quebrou duas vezes; use o truque do `text-v3`).
  - Se a taxa de acerto do teste abaixo ficar abaixo de 95% com o Haiku, meça o `claude-sonnet-5-5` só no roteamento e me mostre acerto × custo por turno antes de trocar.
- **Áudio:** a transcrição entra exatamente como texto, pelo mesmo agente. O "Entendi: … Confere?" só aparece quando houver dado sensível para gravar (CPF, valor, telefone). Para um pedido simples ("quero fazer um processo"), a IA já age, sem pedir confirmação da transcrição.
- **Tom:** natural, curto, em português do dia a dia. Uma pergunta por vez, ou até 3 dados agrupados. Emojis com moderação.

## Primeiro: o bug
Ache nos logs por que "quero fazer um processo para locação" (áudio, hoje, meu número) foi para a busca. Exemplos de causa: modo Menu, roteador por palavra-chave antes da IA, ou a IA falhando e caindo no fallback. Relate a causa exata.

## Testes
- **Conjunto de pelo menos 80 mensagens reais de corretor:**
  - com gírias, erros de transcrição ("alo deu" = aluguel), áudios longos e pedidos duplos;
  - pedidos no meio de fluxo, saudações, números soltos depois do menu, pedidos fora do escopo ("qual a previsão do tempo" → resposta educada).
  - Para cada uma: a ferramenta ou ação esperada.
  - Meça o acerto com a IA real (meta: 95% ou mais) e o custo por turno.
- **Conversa completa no simulador** com os exemplos 1 a 6 acima, inclusive o do Thiago (lead + busca).
- **Regressão:** o menu numerado continua funcionando; IA desligada → menu com a mensagem guardada; outra conta nunca aparece na busca.

## Ritmo e relatório
- Mesmo ritmo das rodadas: testes do que mudou, um build, bateria completa no fim em segundo plano, commits por parte.
- Relatório em até 12 linhas:
  - a causa do bug;
  - acerto e custo por turno (Haiku, e Sonnet se medido);
  - o que mudou para o corretor;
  - os commits.
