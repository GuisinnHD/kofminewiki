# Wiki KOF Mine

Site estático (um único `index.html`, sem build). Discord: https://discord.gg/xjjZAAqCzh

## Publicar no GitHub Pages
1. Suba todos estes arquivos na raiz de um repositório.
2. Settings → Pages → Branch `main`, pasta `/ (root)`.
3. Troque `SEU-USUARIO` e `SEU-REPO` pela URL do Pages em **index.html, robots.txt e sitemap.xml**:
   `sed -i 's#SEU-USUARIO.github.io/SEU-REPO#meuuser.github.io/meurepo#g' index.html robots.txt sitemap.xml`
4. Teste o embed colando o link num canal do Discord. Se o preview antigo ficar em cache, adicione `?v=2` ao link.

## Editar
- Datas de abertura: bloco `DATAS` no fim do `index.html`.
- Imagem do embed do Discord: `assets/img/og.jpg` (1200x630).
- Ícones de craft: `assets/craft/` (PNG 128x128, pixel-art).
