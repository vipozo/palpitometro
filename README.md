# Palpitômetro

Site do bolão de palpites do grupo. As telas são um arquivo só (`index.html`), publicado pelo GitHub Pages; os dados ficam num projeto Supabase.

- Cada participante entra escolhendo o nome e digitando um PIN de 4 números, criado no primeiro acesso. O organizador inclui as pessoas na aba Admin; o link pessoal continua valendo como alternativa.
- A chave do Supabase no `index.html` é a chave publicável, feita para ficar no navegador. As tabelas não podem ser lidas nem alteradas direto: tudo passa por funções do banco que conferem o acesso de cada pessoa.


O Palpitômetro é uma brincadeira entre amigos, sem apostas e sem dinheiro envolvido. Todos os direitos reservados: é proibida a cópia ou reprodução sem autorização. Veja o arquivo `LICENSE`.
