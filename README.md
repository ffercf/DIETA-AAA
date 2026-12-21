# Dieta AAA

Aplicativo web do livro **Dieta AAA: Antiácida, Antioxidante, Anti-inflamatória e sua abordagem na dietética oriental**, de Fernando Fernandes, Antonio Moreira, Mônica Gandarela e Tânia Motta (Livraria e Editora Andreoli, 2017).

## O que tem no aplicativo

- A roda dos cinco elementos (Fogo, Terra, Metal, Água e Madeira), com órgão, sabor, alimentos, síndromes e receitas de cada um
- A Tabela AAA com 136 alimentos, busca e filtros por propriedade, natureza e sabor
- O teste "Sou mais Yin ou mais Yang?" com as orientações de cada perfil
- 31 síndromes energéticas, com busca por sintoma
- 48 receitas e os cardápios Yin e Yang

As respostas do teste ficam salvas só no navegador de quem usa.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O aplicativo inteiro: páginas, dados e código |
| `capa.jpg` | Capa do livro, usada na página inicial |
| `roda.webp` | A roda dos cinco elementos da capa, usada no topo da página inicial |
| `apple-touch-icon.png`, `icone-192.png`, `icone-512.png`, `favicon.png` | Ícone do aplicativo na tela do celular e na aba do navegador |
| `manifest.json` | Nome e ícone do aplicativo quando ele é adicionado à tela inicial |
| `preview.jpg` | Imagem que aparece quando o link é compartilhado |

Não precisa instalar nada, nem fazer build.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub, por exemplo `dieta-aaa`.
2. Envie todos os arquivos para a raiz do repositório, fora de qualquer pasta (botão **Add file → Upload files**).
3. Vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`. Clique em **Save**.
5. Em alguns minutos o endereço aparece na mesma tela, no formato `https://SEU-USUARIO.github.io/dieta-aaa/`.

## Observações sobre o conteúdo

- Nove preparações aparecem no livro só com foto. No aplicativo, elas têm um modo de preparo sugerido, marcado como sugestão que não faz parte do texto do livro.
- Na tabela do livro, a couve de Bruxelas está sem sabor, e a síndrome de deficiência do Yin do coração está sem sabor e temperatura. O aplicativo mostra essas informações como "não informado".

As informações não substituem a avaliação de um profissional de Acupuntura e de um Nutricionista.

© 2017 Livraria e Editora Andreoli. Todos os direitos reservados aos autores e à editora.
