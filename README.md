# AIION · Controle financeiro

Sistema de gestão financeira da AIION LTDA: painel, lançamentos, contas bancárias, contas a pagar e a receber (com confirmação e comprovante), cartões de crédito, fixas e variáveis, dívidas, investimentos, notas fiscais, clientes e fluxo de caixa.

- `index.html`: o app inteiro (HTML, CSS e JavaScript), pronto para o Vercel como site estático.
- Dados: Supabase (`nsgzbwppydqqahhvtcit`), tabela `public.docs` com RLS (cada usuário só vê os próprios registros) e bucket privado `comprovantes`.
- Acesso: login com e-mail e senha do Supabase Auth.
- A página usa só a chave publicável (`sb_publishable_...`). A chave secreta nunca entra neste repositório.
- O arquivo SQL com a estrutura e os dados fica fora do repositório.
