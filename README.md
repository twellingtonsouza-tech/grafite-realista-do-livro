# Grafite Realista do Livro

Skill em português para dar acabamento de lápis grafite a ilustrações existentes. O traço cruza em pontos de sombra para dar profundidade, sem redesenhar o personagem.

## Instalar no Codex

1. Baixe o [ZIP do repositório](https://github.com/twellingtonsouza-tech/grafite-realista-do-livro/archive/refs/heads/main.zip) e extraia.
2. Copie a pasta `skills/grafite-realista-do-livro` inteira para `~/.agents/skills/` (uso pessoal) ou `.agents/skills/` dentro do projeto. Veja a [documentação de skills do Codex](https://developers.openai.com/codex/skills).
3. Em uma nova conversa, anexe a imagem e peça: `Use $grafite-realista-do-livro nesta ilustração.`

A skill não inclui um gerador de imagens. Para editar a arte, o ambiente precisa ter uma ferramenta de edição de imagens disponível. Sem essa ferramenta, use o prompt abaixo em um chat que aceite imagens.

## Usar sem instalar

Anexe a arte a editar. Se tiver uma referência de traço que você possa usar, anexe-a como segunda imagem. Cole:

> Edite a imagem 1 para parecer um desenho realista a lápis grafite sobre papel branco. Se houver uma imagem 2, use-a só como referência de textura e traço, sem importar personagens ou composição. Preserve identidade, olhos, expressão, pose, proporções, enquadramento e figurino. Faça os primeiros traços acompanharem o volume. Nas sombras sob o queixo, entre mechas e nas dobras da roupa, cruze duas direções de traço com pressão e espaçamento variados. Deixe olhos e áreas iluminadas limpos. Evite grade uniforme, granulação artificial e aparência de render 3D.

O repositório contém apenas instruções e prompt, sem imagens do livro.
