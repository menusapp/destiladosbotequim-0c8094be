# Revisão geral: Destilados Botequim (https://destilado.simpliaos.online)

Objetivo: confirmar que o sistema funciona de ponta a ponta para o cliente, o restaurante e o admin. Primeiro **revisar e relatar**. Corrigir sozinho só o que for claramente seguro. O que for arriscado, perguntar antes.

## Regras
- Não mexa em outros sistemas (loja, rodagem, rods, maryeliramos, CRM, BrokerBeetle, evolution_api, NPM), salvo ler config do proxy.
- Nunca `docker system prune`. Um build por vez. Backup antes de qualquer alteração.
- **Pedido de teste:**
  - só com itens/cliente marcados "TESTE — apagar";
  - cancele ou apague no fim;
  - nada de pagamento real;
  - se houver impressora ou aviso ao restaurante, avise antes de disparar.
- Não mostre senhas nem chaves no relatório. Logins de teste: os do `~/SECRETS-sistemas.txt`. Se faltar algum, diga qual.

## O que revisar
1. **Infra:**
   - container e porta, proxy do NPM, HTTPS e certificado;
   - redirecionamento http→https;
   - recarregar a página em rota interna (SPA sem 404, `try_files`);
   - cache dos arquivos (index sem cache, assets com hash);
   - compressão, headers de segurança;
   - restart automático;
   - se a porta 8081 ficou fechada para fora;
   - se os endereços antigos (sslip.io, IP:8081) estão desligados ou redirecionando.
2. **Configuração:**
   - variáveis do front (URL e chave pública do Supabase certas, nenhuma chave secreta no bundle);
   - Site URL e Redirect URLs do Supabase com `https://destilado.simpliaos.online`;
   - e-mails de recuperação de senha apontando para o domínio novo.
3. **Fluxos, com Playwright no desktop e no celular:**
   - **Cliente:** abrir o cardápio, categorias, busca, fotos, adicionar ao carrinho, observações, finalizar o pedido, acompanhar o status;
   - **Restaurante:** login, receber o pedido em tempo real, mudar o status, cardápio (criar/editar/ocultar item, foto, preço), mesas/totem se houver, relatórios;
   - **Admin:** login, usuários e papéis, configurações;
   - **Login/logout,** "esqueci a senha", sessão expirada, acesso negado a quem não tem papel.
4. **Segurança do Supabase:**
   - RLS ligada nas tabelas;
   - cliente anônimo não lê pedidos de outros nem dados de admin;
   - storage das fotos (público só o que deve ser);
   - funções e edge functions com chave certa.
5. **Qualidade:**
   - erros no console e chamadas com falha (4xx/5xx);
   - textos quebrados, links mortos, imagens faltando;
   - tempo de carregamento (Lighthouse do cardápio no celular);
   - layout no celular.
6. **Backup:** existe backup do banco do Destilado (Supabase) e do front? Se não, proponha.

## Relatório (até 25 linhas)
- O que está OK.
- O que estava errado e você corrigiu (com commit).
- O que está errado e precisa da minha decisão.
- Riscos, em ordem de gravidade.
- Prints dos fluxos principais em `~/revisao-destilado/`.
