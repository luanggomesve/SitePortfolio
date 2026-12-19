# Portfólio — Luan Gomes | Video Editor

Site estático de arquivo único (`index.html`): HTML + CSS + JavaScript juntos, sem build e sem dependências (só a fonte Montserrat, via Google Fonts).

## O que o site tem
- Cabeçalho com foto circular, nome e subtítulo "Talking Head Specialist"
- Fundo escuro (#121212) com degradê verde suave, fixo ao rolar
- **Presentation Video:** 1 card 16:9 em destaque, no topo
- **Videos (long-form):** 2 cards 16:9, miniatura `maxresdefault.jpg` com fallback automático para `hqdefault.jpg`
- **Shorts / Reels:** 3 cards verticais 9:16
- Clique (ou Enter/Espaço) no card: a miniatura vira o player do YouTube **dentro do site**, já tocando (nada redireciona)
- **Um vídeo por vez:** ao dar play em outro card, o vídeo que estava tocando para e volta para a miniatura (ao voltar nele, recomeça do início)
- Ícones de contato: Email (abre o app de email; se não houver app, mostra uma janela com o endereço, "Copiar" e "Abrir no Gmail"), X (nova aba) e Discord (modal com botão "Copiar", fecha com X, clique fora ou Esc)
- Seção "My story"
- Mobile: vídeos longos em 1 coluna; shorts em 2 colunas (≤ 900px) e 1 coluna (≤ 340px); sem rolagem horizontal

## Como trocar o conteúdo

### Vídeos e shorts
Abra `index.html` e procure `data-id=`. Cada card (Presentation, long-form e shorts) tem o ID do vídeo:

```html
<div class="card long" data-id="aWsRLIiS_mE" ...>
```

O ID é o trecho da URL do YouTube:
- `https://www.youtube.com/watch?v=`**`dQw4w9WgXcQ`** → `dQw4w9WgXcQ`
- `https://www.youtube.com/shorts/`**`AbCdEfGhIjK`** → `AbCdEfGhIjK`
- `https://youtu.be/`**`dQw4w9WgXcQ`** → `dQw4w9WgXcQ`

Os vídeos precisam permitir incorporação (embed) no YouTube.

Para adicionar um terceiro vídeo long-form, copie uma linha `<div class="card long" ...>` da seção "Videos · Long-form", troque o `data-id` e, no CSS, mude `.grid-long` de `repeat(2,` para `repeat(3,`.

Se trocar a miniatura de um vídeo no YouTube, o site a atualiza sozinho, mas o YouTube e o navegador podem demorar a limpar o cache (tente Ctrl+F5).

### Foto
Converta sua foto para base64 (ex.: https://www.base64-image.de ou, no PowerShell:
`[Convert]::ToBase64String([IO.File]::ReadAllBytes("foto.jpg"))`). Depois, na tag `<img class="avatar" ...>`, troque o `src` por:

```
src="data:image/jpeg;base64,COLE_AQUI"
```

Use uma imagem quadrada, de preferência até ~320×320 px, para o arquivo ficar leve.
(Alternativa: coloque `foto.jpg` na mesma pasta e use `src="foto.jpg"`.)

### Textos
Edite diretamente no HTML: nome/subtítulo (`<header>`), título e parágrafos em `<section class="about">`.

### Contatos
- Email: troque o endereço em 3 lugares do `index.html`: o `href="mailto:..."` do ícone, o texto `luanggomes.ve@gmail.com` dentro do JavaScript (função `open`) e o `to=...` do link do botão `gmailBtn`.
  - O `mailto:` abre o app de email do visitante. Em computadores sem app de email configurado ele não faz nada, por isso o site mostra, após ~1 segundo, a janela com o endereço, o botão "Copiar" e o botão "Abrir no Gmail".
- X: `href="https://x.com/..."`
- Discord: texto dentro de `<div class="user" id="discordUser">`

Para adicionar outro ícone (YouTube, Instagram...), copie um bloco `<a ...>` da seção `.social` e troque o `href` e o `<svg>`.

### Cores e fonte
No começo do `<style>`:

```css
--bg:#121212;      /* fundo */
--text:#ffffff;    /* texto */
--accent:#1ed760;  /* destaque (hover, botões, detalhes) */
```

O degradê verde do fundo fica no CSS, no bloco `/* BACKGROUND */` (os valores `.30`, `.18` e `.24` controlam a intensidade de cada brilho).

A fonte é trocada na linha `<link href="https://fonts.googleapis.com/css2?family=Montserrat...">` e em `font-family` no `body`.

## Erro 153 do YouTube ("erro de configuração do player")
Acontece quando o `index.html` é aberto com duplo clique (endereço `file:///...`): o YouTube bloqueia o player sem saber de qual site vem o pedido. Não é defeito do site. Teste sempre por um endereço web:
- depois de publicar na Vercel (`https://...vercel.app`); ou
- localmente, rodando `python -m http.server 8000` na pasta do site e abrindo `http://localhost:8000`.

Se o erro persistir no site publicado, confira se o vídeo permite incorporação (YouTube Studio → Conteúdo → vídeo → Mostrar mais → "Permitir incorporação").

## Publicar no GitHub e hospedar na Vercel

1. Crie uma conta em https://github.com e clique em **New repository** (ex.: `portfolio`). Deixe público ou privado.
2. Envie os arquivos:
   - Pelo site: **Add file → Upload files**, arraste `index.html` e `README.md` e clique em **Commit changes**; ou
   - Pelo terminal, dentro da pasta do site:
     ```powershell
     git init
     git add .
     git commit -m "Primeira versão do portfólio"
     git branch -M main
     git remote add origin https://github.com/SEU_USUARIO/portfolio.git
     git push -u origin main
     ```
3. Acesse https://vercel.com e entre com sua conta do GitHub.
4. Clique em **Add New… → Project** e escolha o repositório `portfolio` (**Import**).
5. Configuração: **Framework Preset = Other**; deixe Build Command e Output Directory vazios. Clique em **Deploy**.
6. Em ~30 segundos o site fica no ar em `https://portfolio-xxxx.vercel.app`.
7. Domínio próprio (opcional): **Settings → Domains** no projeto.

A cada novo commit no GitHub, a Vercel republica automaticamente.
