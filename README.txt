ARTE CONECTADA — PROTÓTIPO VISUAL 1.0

CONTEÚDO
- index.html: site demonstrativo com galeria 3D navegável, catálogo e fichas das obras.
- assets/: três fotografias originais fornecidas na conversa.
- data-artist.json: campos institucionais e de contato a preencher.
- data-artworks.json: cadastro inicial das três obras, com metadados em branco.

COMO ABRIR
1. Extraia o ZIP em uma pasta.
2. Abra um terminal nessa pasta.
3. Execute: python -m http.server 8000
4. Abra no navegador: http://localhost:8000

A galeria carrega Three.js por CDN, portanto a primeira abertura exige conexão com a internet.

CONTROLES
- Computador: W/A/S/D ou setas para caminhar; mouse para olhar. Duplo clique na área 3D ativa o controle de olhar por mouse. Clique em uma pintura para abrir a ficha.
- Celular: arraste a área da galeria para olhar e use o controle direcional na tela para caminhar.

DADOS PENDENTES
Nome e biografia do artista, títulos, técnicas, dimensões, ano e descrições das obras, número oficial do WhatsApp e domínio.

OBSERVAÇÕES
- Os títulos e dados técnicos não foram inventados; estão marcados como pendentes.
- O botão de contato está preparado, mas só poderá abrir uma conversa real depois de inserir o número oficial no código/configuração.
- Este é um protótipo front-end. Ainda não possui painel administrativo conectado a banco de dados, autenticação ou publicação em domínio.
- Para uso público, será necessário revisar desempenho, acessibilidade, controles móveis, política de privacidade e integrar o formulário/WhatsApp real.
