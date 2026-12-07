# Como colocar um arquivo novo no site do Zé Graxa
nSite no ar: **https://ozegraxa.github.io** (o link da bio).

O site tem duas partes que importam:
- a pasta **`arquivos/`**, onde ficam os PDFs (ou qualquer arquivo) para baixar;
- o arquivo **`arquivos.json`**, que é a lista que aparece no site (título, descrição e nome do arquivo).

## Jeito mais fácil: me pedir
Coloque o arquivo novo em qualquer pasta e me diga:
"sobe o arquivo X no site do Zé, com o título Y".
Eu copio para `arquivos/`, adiciono na lista e publico.

## Fazendo você mesmo, pelo site do GitHub
1. Entre no GitHub com a conta **ozegraxa**, abra https://github.com/ozegraxa/ozegraxa.github.io e entre na pasta `arquivos`.
2. Clique em **Add file → Upload files**, arraste o PDF e clique em **Commit changes**.
3. Volte para a pasta principal, abra `arquivos.json` e clique no lápis (editar).
4. Copie um bloco existente e troque os dados. Exemplo:

```json
  {
    "arquivo": "nome-do-arquivo.pdf",
    "titulo": "Título que aparece no site",
    "descricao": "Uma frase dizendo o que tem no arquivo.",
    "categoria": "Manutenção",
    "palavras": "pneu óleo freio (palavras que a pessoa pode buscar)",
    "capa": "img/capa-do-arquivo.jpg",
    "novo": true
  }
```

   Atenção às vírgulas: entre um bloco e outro tem vírgula, depois do último não tem.
5. Clique em **Commit changes**. Em 1 ou 2 minutos o site atualiza sozinho.

## Cuidados
- Use nomes de arquivo sem acento e sem espaço (ex.: `checklist-pneus.pdf`).
- Arquivos até uns 20 MB ficam bem. Vídeos grandes, melhor deixar no YouTube.
- Só suba arquivos que são seus. Nada de material comprado de terceiros (como os arquivos da skill).
- `"categoria"` cria os botões de filtro lá em cima (ex.: Manutenção, Viagem, Pneus). Repita o mesmo nome para agrupar.
- `"palavras"` são termos extras para a busca do site (não aparecem no card).
- `"capa"` é a imagem do card (suba em `img/`). Se não tiver, deixe `""` e o card fica sem imagem.
- `"novo": true` mostra a etiqueta vermelha "Novo" e coloca o arquivo primeiro. Use `false` nos antigos.
