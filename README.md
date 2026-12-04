# RD IMPORTS313

Site de indicações de produtos da Shopee (links de afiliado). Site estático: não tem servidor nem banco de dados.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O site (visual, busca, filtros, favoritos) |
| `products.json` | **A lista de produtos. É o único arquivo que você edita no dia a dia.** |
| `imagens/` | Fotos dos produtos |
| `hero.png` | (Opcional) imagem do banner, à direita do título. Se não existir, o site funciona normalmente |

## Como atualizar os produtos

1. No GitHub, abra o repositório e clique em `products.json`, depois no lápis (**Edit**).
2. Cada produto é um bloco assim:

```json
{
  "id": "smartwatch-s11-pro-mini",
  "nome": "Smartwatch S11 Pro Mini",
  "desc": "Tecnologia, estilo e praticidade no seu dia a dia.",
  "cat": "Eletrônicos",
  "preco": "",
  "link": "",
  "foto": ""
}
```

| Campo | O que colocar |
|---|---|
| `id` | Um nome único, sem espaços nem acentos (ex.: `fone-bluetooth`). Usado nos favoritos |
| `nome` | Nome do produto |
| `desc` | Descrição curta |
| `cat` | Exatamente uma destas: `Eletrônicos`, `Suplementos`, `Beleza`, `Casa e Cozinha`, `Ofertas Especiais` |
| `preco` | Texto livre (ex.: `"R$ 99,90"`). Deixe `""` para não mostrar preço |
| `link` | Seu link de afiliado da Shopee, começando com `https://`. Vazio = botão "Link em breve" |
| `foto` | Caminho da foto (veja abaixo) ou `""` |

3. Para **adicionar** um produto, copie um bloco inteiro, coloque uma **vírgula** entre os blocos e edite os campos.
4. Para **excluir**, apague o bloco inteiro (cuidado com as vírgulas: o último bloco não leva vírgula).
5. Clique em **Commit changes**. Em 1 a 2 minutos o site atualiza (se não aparecer, aperte Ctrl+F5).

Dica: se o site mostrar os produtos de exemplo depois de você editar, provavelmente há uma vírgula faltando ou sobrando. Cole o conteúdo em jsonlint.com para achar o erro.

### Fotos

- **Foto no próprio site:** envie o arquivo para a pasta `imagens/` (Add file → Upload files) e use `"foto": "imagens/nome-do-arquivo.jpg"`. Prefira imagens leves (até uns 150 KB, cerca de 600 px).
- **Foto de outro endereço:** use o endereço completo `https://...`. Só use imagens que você tem direito de usar.

## Contato e vídeos

No começo do script do `index.html` há o bloco `CONFIG`: preencha `whatsapp`, `instagram` e `videos` para mostrar esses links. Vazio mostra "Em breve".

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub (qualquer nome, ex.: `rdimports313`).
2. Envie **o conteúdo desta pasta** (Add file → Upload files). O `index.html` deve ficar na raiz do repositório, e não dentro de uma subpasta. Inclua o arquivo `.nojekyll`.
3. Vá em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. O endereço será `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

Os caminhos do site são relativos, então funcionam com qualquer nome de repositório.

## Testar no computador

Dê dois cliques no `index.html`. Neste modo o navegador pode bloquear a leitura do `products.json` e o site mostra os 4 produtos de exemplo. Para testar o arquivo de verdade, abra um terminal na pasta, rode `python -m http.server` e acesse `http://localhost:8000`.

## Aviso importante

Não coloque preços ou links que você não tenha conferido na Shopee. Preços mudam; por isso o campo `preco` é opcional.
