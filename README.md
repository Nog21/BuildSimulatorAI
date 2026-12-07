# BuildSimulatorAI — Simulador de Builds Ragnarok Latam

Simulador de builds para **Ragnarok Online Latam (PC)**, feito com ajuda de IA. Monte sua build escolhendo a classe, distribuindo pontos de status, talentos e habilidades por geração, com os totais conferidos automaticamente — no formato do simulador MeuRag.

## O que tem aqui

- **16 linhas de classes** — todas as classes 3ª e 4ª do Ragnarok Latam, além das linhas expandidas (Hiperaprendiz, Taekwon, Guerrilheiro, Ninja e outras)
- **581 habilidades** com descrição própria, no estilo do wiki oficial, com seção **"Valores por nível"** (dano, SP, duração e acertos por nível aprendido) e tipo/elemento/alcance
- **Status e talentos** — distribuição por geração com pré-requisitos e trava de progressão (é preciso gastar todos os pontos da geração anterior para liberar a próxima)
- **Presets prontos** — builds salvas de exemplo, como Sicário crítico e Feiticeiro Punho Arcano (PvE)
- **Builds salvas** — salve suas builds no navegador (localStorage) e carregue quando quiser
- **Selo "Sem confirmação no LATAM"** — marca habilidades e builds ainda sem confirmação oficial no servidor Latam
- **Ícones oficiais das skills e sprites das 4ª classes** — quando o arquivo de imagem está presente; sem ele, a skill mostra uma plaquinha com as iniciais e o simulador continua funcionando normalmente
- **Responsivo** — funciona no computador e no celular

## Como usar

1. Abra o `index.html` no navegador, ou acesse o site publicado (veja "Publicar com GitHub Pages" abaixo).
2. Escolha a classe na primeira tela.
3. Distribua os pontos de status, talentos e habilidades por geração.
4. Salve a build para guardá-la no navegador, ou copie o texto da build para compartilhar.

Os dados de builds salvas ficam no navegador de quem usa (localStorage) — não são enviados a nenhum servidor.

## Publicar com GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
3. Selecione a branch **main** e a pasta **/ (root)**.
4. Salve — em alguns minutos o site estará em `https://nog21.github.io/BuildSimulatorAI/`.

## Estrutura do projeto

- `index.html` — o simulador completo (HTML, CSS e JavaScript em um único arquivo)
- `assets/icons/` — ícones oficiais das habilidades (PNG)
- `assets/sprites/` — sprites das 4ª classes (PNG)
- `space.json` — metadados do projeto
- `icon.webp` — ícone do projeto

> Nota: os arquivos de imagem (`assets/` e `icon.webp`) não estão versionados neste repositório porque o envio foi feito em modo texto; o simulador funciona sem eles, exibindo as iniciais da skill no lugar do ícone. Para vê-los no site publicado, copie a pasta `assets/` para a raiz do repositório.

## Links oficiais

- Site oficial do Ragnarok Latam: https://ro.gnjoyamericas.com/pt/main
