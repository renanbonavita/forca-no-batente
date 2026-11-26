# Roteiro de testes manuais

Os testes automáticos (`npm test` e `npm run e2e`) já conferem: duração de 180 s, sorteio, biblioteca, .ics, código de recuperação, modo empresa, offline, contraste e o fluxo completo em iPhone simulado. **O que só dá para ver no aparelho de verdade** está abaixo. Marque ✅ ou anote o problema.

Antes de testar, abra uma vez `SEU-SITE/?c=demo` para ligar o modo empresa.

## iPhone — Safari
- [ ] Aviso aparece na primeira vez; "Termos de uso" abre e volta.
- [ ] BORA: a **voz fala em português** logo no aquecimento (volume ligado, chave lateral sem o modo silencioso).
- [ ] Legendas aparecem em todas as falas.
- [ ] Bipes nos últimos 3 segundos de cada etapa.
- [ ] **Tela não apaga** durante os 3 minutos (iOS 16.4+). Em versão antiga, aparece "Mantenha a tela ligada".
- [ ] Sair do Safari no meio: a pausa **pausa** e continua ao voltar.
- [ ] Pausar, Pular e Versão mais fácil funcionam.
- [ ] Tela final: confete (some com "Reduzir animações" ligado).
- [ ] Rodapé "Lembretes" → escolher horário → "Adicionar à agenda" → abre o Calendário → 3 eventos de seg a sex, 3 min.
- [ ] Durante a pausa, o gesto/botão **voltar** do celular pergunta se quer encerrar.
- [ ] Legenda e botões ficam sempre visíveis na parte de baixo da pausa, sem rolar.

## iPhone — tela de início
- [ ] "Usar sem internet" (topo) abre os passos; seguir os passos instala o ícone **Força no Batente**.
- [ ] Dentro do app instalado, "Usar sem internet" **não** aparece.
- [ ] Abrir pelo ícone: abre sem a barra do Safari.
- [ ] A contagem começou do zero? Se sim, usar "Meu código" (anotado antes) e restaurar.
- [ ] Modo avião + abrir pelo ícone: **funciona offline** e faz uma pausa completa.

## iPhone — navegadores internos
- [ ] Enviar o link no **WhatsApp** e abrir: o app funciona; "Usar sem internet" orienta abrir no Safari.
- [ ] Abrir o link pela bio/direct do **Instagram**: aparece "Você está no navegador interno do Instagram".

## Android — Chrome
- [ ] Voz em português, legendas e bipes.
- [ ] "Usar sem internet" abre o **pedido de instalação** do Chrome; o ícone aparece.
- [ ] Tela não apaga durante a pausa.
- [ ] Offline funciona depois de instalado.
- [ ] "Lembretes" → "Usar o Google Agenda" cria o evento recorrente.

## Código de recuperação
- [ ] Fazer 2 pausas → rodapé "Meu código" mostra FNB-2 → "Copiar link".
- [ ] Abrir o link em outra aba anônima → abre "Meu código" perguntando "Restaurar para a pausa 2?" → Sim → Voltar → mostra "Pausa nº 3".

## Acessibilidade
- [ ] **VoiceOver** (iPhone: Ajustes → Acessibilidade) lê os botões e as legendas.
- [ ] **TalkBack** (Android) idem.
- [ ] Com a fonte do sistema aumentada, nada fica cortado.
- [ ] Sobre → "Voz e animações": desligar a voz deixa só as legendas; "Reduzir animações" tira o confete.
- [ ] iPhone SE (ou tela pequena): a tela inicial cabe sem rolar.

## Contador de acessos (depois de ligar o GoatCounter)
- [ ] Fazer 1 pausa pelo link `?c=demo` → em até 1 minuto aparece `evento/treino_concluido/demo/nivel-1` no painel.
