# Site académico — João Piedade, Ph.D.

Site estático, sem servidor nem base de dados: pode ser alojado em qualquer serviço de páginas estáticas (GitHub Pages, Netlify, Cloudflare Pages ou o servidor web do IE-ULisboa).

## Conteúdo da pasta

| Ficheiro / pasta | Função |
|---|---|
| `index.html` | O site completo (7 páginas, versão inglesa por defeito e versão portuguesa) |
| `assets/` | Gráficos de publicações e de citações (EN e PT) e, opcionalmente, a fotografia |
| `.nojekyll` | Necessário no GitHub Pages; não apagar |

## Antes de publicar

1. **Fotografia.** Coloque a fotografia em `assets/portrait.jpg` (formato retrato, cerca de 560 × 680 px). Sem ela, o site mostra as iniciais «JP».

## Publicar no GitHub Pages (gratuito)

1. Crie uma conta em github.com e um repositório novo, por exemplo `jmpiedade-site`, público.
2. Em **Add file › Upload files**, arraste o conteúdo desta pasta (não a pasta em si) e confirme com **Commit changes**.
3. Em **Settings › Pages**, escolha **Deploy from a branch**, ramo `main`, pasta `/ (root)`, e guarde.
4. Ao fim de um ou dois minutos o site fica disponível em `https://<utilizador>.github.io/jmpiedade-site/`.

## Usar o domínio jmpiedade.pt

O domínio aponta atualmente para o Google Sites. Para o mudar para o novo site:

1. No GitHub, em **Settings › Pages › Custom domain**, escreva `www.jmpiedade.pt` e guarde (o GitHub cria um ficheiro `CNAME`).
2. No painel do registo do domínio, substitua o registo do Google Sites por um registo **CNAME** de `www` para `<utilizador>.github.io`.
3. Para o domínio sem «www», crie registos **A** para 185.199.108.153, 185.199.109.153, 185.199.110.153 e 185.199.111.153.
4. Depois da propagação (até 24 h), ative **Enforce HTTPS** em Settings › Pages.

Até concluir este passo, o Google Sites continua a funcionar no domínio atual.

## Endereços das páginas

`#home`, `#about`, `#research`, `#publications`, `#teaching`, `#talks`, `#service`. Para abrir diretamente em português, acrescente `?lang=pt` antes do `#` (ex.: `https://www.jmpiedade.pt/?lang=pt#publications`). A escolha de idioma fica memorizada no navegador do visitante.

## Atualizar o conteúdo

O conteúdo do «Registo completo» de cada página foi gerado a partir dos CV em português e em inglês (dezembro de 2026). Para pequenas alterações, edite o `index.html` num editor de texto: cada página existe em duas versões, `id="p-<página>-en"` e `id="p-<página>-pt"`. Para atualizações maiores, peça ao Claude para regenerar o site a partir dos CV atualizados.
