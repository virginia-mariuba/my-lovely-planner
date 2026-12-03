# My Lovely Planner ♡

Um planner online com login: calendário, tarefas, faculdade (disciplinas, grade, provas e notas), finanças por mês, hábitos, compromissos e arquivos. Cada pessoa cria a própria conta e só vê os próprios dados. As cores, a foto de capa e as iniciais do perfil são personalizáveis.

## Como é feito

- Site em HTML, CSS e JavaScript puro (um arquivo `index.html` e um `config.js`)
- [Supabase](https://supabase.com): login, banco de dados e armazenamento de arquivos
- [Vercel](https://vercel.com): hospedagem

## Criar a sua própria cópia

1. Crie um projeto no Supabase e rode, no **SQL Editor**, primeiro o `supabase.sql` e depois o `supabase-v2.sql`.
2. Em **Authentication → URL Configuration**, coloque o endereço do seu site em *Site URL*.
3. Edite o `config.js` com a **Project URL** e a **Publishable key** (`sb_publishable_...`). Nunca use a Secret key nem a `service_role`.
4. Publique o repositório na Vercel.

## Segurança

A chave publicável pode ficar no código: quem protege os dados são as regras de acesso (RLS) criadas pelos arquivos `.sql`, que deixam cada conta ver apenas as próprias linhas e os próprios arquivos.
