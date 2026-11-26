# Força no Batente ⏱️💪

Web app (PWA) de **pausa ativa de 3 minutos** no trabalho, em casa ou no escritório, para quem passa o dia na cadeira. Sem cadastro e sem backend: são só arquivos estáticos, publicados de graça no GitHub Pages.

- **Endereço:** https://renanbonavita.github.io/forca-no-batente/
- **Modelo:** quem paga são as empresas. Cada empresa ganha um link próprio (`?c=empresa-x`) e um relatório só com números agregados da equipe.
- **Mesmo motor do Força na Caneta.** Veja o `FRAMEWORK.md` para saber o que é motor (igual nos dois apps) e o que é produto (só deste app).

## Como a pausa funciona

15 s de aquecimento + 4 movimentos de 30 s + 3 trocas de 10 s + 15 s de respiração final = **180 s**. Níveis: **Destravando** (pausas 1–10), **No ritmo** (11–30) e **Expediente Forte** (31+). Lembretes padrão às 10h, 14h e 16h, de segunda a sexta.

## O que tem nesta pasta

| Arquivo | Para que serve | Você vai editar? |
|---|---|---|
| `config.json` | Nome, duração, níveis, cores, textos de tela, responsável técnico, patrocinador, elástico, contador de acessos, falas e frases | **Sim** |
| `exercicios.json` | Os 24 movimentos (8 por nível, 2 por grupo) | Às vezes |
| `clinicas.json` | **Empresas clientes** (o nome do arquivo ficou "clinicas" porque o motor usa esse nome) | **Sim** |
| `termos.html` | Termos de uso e privacidade (inclui a regra do relatório agregado para empresas) | **Sim** (marcadores `[ ]`) |
| `index.html` | Textos das telas (aviso, início, Sobre, perguntas frequentes) | Às vezes |
| `manifest.json`, `icons/`, `og-image.png` | Nome e ícone na tela de início, prévia do link | Não |
| `img/` | Ilustrações provisórias, uma por movimento | Não |
| `videos/`, `audio/` | Onde entram os vídeos e áudios gravados | Quando gravar |
| `ROTEIRO-GRAVACAO.md` | Lista dos vídeos e áudios, com os textos | Para gravar |
| `TESTES.md` | Roteiro de testes no iPhone e no Android | Para testar |
| `app.js`, `js/`, `styles.css`, `sw.js`, `termos.js`, `tools/` | O motor (igual ao Força na Caneta) | Não |

## Empresas (modo empresa)

1. Coloque o logo da empresa em `clinicas/` (SVG ou PNG quadrado, até 50 KB).
2. Em `clinicas.json`, adicione uma linha:
   ```json
   { "id": "empresa-x", "nome": "Empresa X", "logo": "clinicas/empresa-x.svg", "cor": "#14544B" }
   ```
3. Mande para a empresa o link `https://renanbonavita.github.io/forca-no-batente/?c=empresa-x`. Na tela inicial aparece **"Oferecido por Empresa X"** (o texto fica em `config.json → textos.selo_parceiro`).
4. **Relatório:** no GoatCounter, filtre os caminhos por `/empresa-x/`. Os números são sempre agregados (ex.: `evento/treino_concluido/empresa-x/nivel-2`); ninguém é identificado. O nome interno dos eventos continua "treino" porque vem do motor.

## Antes de lançar

- [ ] Preencher `responsavel_tecnico` (nome e CREF) e `contato_email` no `config.json`.
- [ ] Preencher os marcadores `[ ]` do `termos.html` (data, contador de acessos, razão social/CNPJ).
- [ ] Mudar `"mostrar_marcadores_de_lugar"` para `false` (some com as caixas tracejadas de patrocinador e elástico).
- [ ] Ligar o contador de acessos (`analytics.goatcounter`).
- [ ] Buscar "Força no Batente" no INPI (classes 41 e 42).
- [ ] Gravar vídeos e áudios (`ROTEIRO-GRAVACAO.md`).
- [ ] Sempre que publicar uma mudança, aumentar a `VERSAO` no `sw.js`.

## Testes

```bash
npm test          # lógica + contraste das cores do produto
npm run e2e       # fluxo completo no navegador (iPhone 13 e iPhone SE simulados)
node tests/verificacao-batente.mjs "$PWD" /tmp   # verificação original do kit
```

Ferramentas: `node tools/gerar-icones.mjs`, `node tools/gerar-og.mjs`, `node tools/gerar-placeholders.mjs`, `node tools/gerar-roteiro.mjs`.
