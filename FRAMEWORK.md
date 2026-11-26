# Framework de micro-treinos (Força na Caneta e família)

Este repositório é o **Força na Caneta**, mas o código serve para qualquer app da família, como o Força no Batente (pausa ativa) ou uma versão 60+. Cada produto vive no **próprio repositório** e no **próprio endereço**, copiando o motor e trocando só os arquivos de produto.

## O que é motor e o que é produto

| Tipo | Arquivos | Ao criar um produto novo |
|---|---|---|
| **Motor** (igual em todos) | `app.js`, `js/logica.js`, `sw.js`, `styles.css`, `termos.js`, `tools/`, `tests/logica.test.mjs`, `tests/contraste.mjs` | Copiar sem mudar. Melhorias no motor são feitas aqui e copiadas para os outros |
| **Produto** (muda em cada um) | `config.json`, `exercicios.json`, `clinicas.json`, `index.html` (textos), `termos.html`, `manifest.json`, `icons/`, `img/`, `og-image.png`, `README.md`, `TESTES.md`, `tests/e2e.mjs` | Reescrever para o produto |

## O bloco `produto` do `config.json`

```json
"produto": {
  "id": "fnc",                       // letras minúsculas, números e hífen; prefixo do armazenamento
  "nome": "Força na Caneta",
  "prefixo_codigo": "FNC",           // código de recuperação: FNC-15
  "prefixos_aceitos": ["DOSE"],      // prefixos antigos que continuam valendo
  "titulo_lembrete": "Treino Força na Caneta – 5 min",
  "descricao_lembrete": "Hora do treino de 5 minutos! ...",
  "lembretes_padrao": ["8:0"],       // um seletor por horário; ex.: ["10:0", "14:0", "16:0"]
  "duracao": { "aquecimento": 30, "exercicio": 40, "descanso": 20, "desaquecimento": 30,
               "descanso_final": true,   // false = sem descanso depois do último movimento
               "total_segundos": 300 },  // conferido pelos testes
  "niveis": [ { "nivel": 1, "nome": "Esquentando", "de": 1, "ate": 6 }, ... , { "nivel": 3, "nome": "...", "de": 16, "ate": null } ],
  "cores": { "principal": "#FF6B4A", "principal_hover": "#F45D3B", "principal_suave": "#FFF0EA",
             "acento": "#B23A1C", "texto_botao": "#2A1A14" }
}
```

### Paleta completa (opcional)

Além das 5 cores acima, `produto.cores` aceita chaves opcionais para trocar o resto da paleta. O que não vier fica com o padrão do `styles.css` (creme do Força na Caneta):

| Chave | Variável CSS | Uso |
|---|---|---|
| `fundo` | `--fundo` | Fundo das telas |
| `superficie` | `--botao` | Fundo de botões, campos e cartões |
| `borda` | `--borda` | Bordas suaves e trilho da barra de progresso |
| `texto` | `--texto` | Texto principal |
| `texto_suave` | `--suave` | Texto secundário |
| `contorno` | `--contorno` | Contorno de botões e campos (mín. 3:1 sobre o fundo) |
| `midia` | `--midia` | Fundo da área do vídeo/ilustração |
| `chao`, `parede` | — | Só nas ilustrações provisórias (`tools/gerar-placeholders.mjs`) |

Atualize também `theme-color` no `index.html`/`termos.html` e as cores do `manifest.json`. O `tests/contraste.mjs` lê o `styles.css` e o `config.json`, então confere automaticamente as cores de qualquer produto.

- **`id` precisa ser diferente em cada produto.** Apps no mesmo domínio (ex.: `usuario.github.io/app-1` e `/app-2`) compartilham o armazenamento do navegador. O `id` separa as contagens. O service worker também separa os caches pelo endereço do app.
- **Cores:** confira o contraste. Se a cor principal for escura, use `"texto_botao": "#FFFFFF"`. Rode `node tests/contraste.mjs` com as cores novas.
- **Duração:** as falas programadas ("a seguir", "faltam 10 s", "troca de lado") tocam em momentos **proporcionais** à duração de cada etapa (`momentosDasFalas` em `js/logica.js`). Etapas curtas funcionam. Mesmo assim, deixe pelo menos **10 s de descanso** para dar tempo de trocar de posição.

## O bloco `textos` (gênero e vocabulário)

`rotulo_sessao` ("Treino" ou "Pausa"), `segundo_do_dia`, `varios_no_dia` (use `{n}`), `titulo_fim` (use `{rotulo}` e `{n}`), `confirmar_encerrar`, `aquecimento_descricao`, `ultimo_descanso_descricao`, `desaquecimento_descricao`, `bora_sub`, `requisitos_inicio`, `selo_parceiro` (modo clínica/empresa: "Indicado por", "Oferecido por"), `restaurar_um` e `restaurar_varios` (pergunta ao restaurar pelo código; use `{n}` e `{prox}`). O que não vier no `config.json` usa o padrão do Força na Caneta.

Para o `selo_parceiro` aparecer, o `index.html` precisa do `<span id="selo-texto">` dentro do `#selo-clinica` (sem ele, fica o texto fixo do HTML).

## Blocos para as ferramentas (`tools/`)

- **`previa`**: textos da imagem de prévia do link (`titulo`, `linha1`, `linha2`, `selo`), usados por `tools/gerar-og.mjs`.
- **`placeholders`**: legendas das telas de aquecimento, descanso e desaquecimento nas ilustrações provisórias.
- **`roteiro`**: orientações de gravação (`cenario`, `modelo`, `voz`) no `ROTEIRO-GRAVACAO.md`.

Os ícones usam `produto.cores.principal` como fundo.

## Exercícios

O formato é o mesmo de sempre. Para objetos, use **`usa_objeto: true`** e a lista **`frases_objeto`** no `config.json` (garrafa, elástico...). O campo antigo `usa_toalha` e a lista `frases_toalha` continuam funcionando.

## Passo a passo para um produto novo

1. Crie o repositório no GitHub (ex.: `forca-no-batente`).
2. Copie **todo** este repositório para lá.
3. Troque os arquivos de produto (tabela acima). No `index.html`, revise todos os textos (aviso, Sobre, perguntas frequentes), as meta tags, o JSON-LD e o `canonical`.
4. Gere ícones, ilustrações, prévia e roteiro: `node tools/gerar-icones.mjs`, `node tools/gerar-placeholders.mjs`, `node tools/gerar-og.mjs`, `node tools/gerar-roteiro.mjs`.
5. Rode `npm test` e adapte o `tests/e2e.mjs` aos textos do produto antes de rodar `npm run e2e`.
6. Publique no GitHub Pages.
