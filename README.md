# Palpitômetro

Site do bolão de palpites do grupo. As telas são um arquivo só (`index.html`), publicado pelo GitHub Pages; os dados ficam num projeto Supabase.

- Cada participante entra pelo próprio link pessoal, sem senha. O organizador inclui as pessoas e gera os links na aba Admin.
- A chave do Supabase no `index.html` é a chave publicável, feita para ficar no navegador. As tabelas não podem ser lidas nem alteradas direto: tudo passa por funções do banco que conferem o link de cada pessoa.
