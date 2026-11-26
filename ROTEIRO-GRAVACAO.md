# Roteiro de gravação — Força no Batente

> Arquivo gerado por `node tools/gerar-roteiro.mjs`. Se mudar exercícios ou frases, gere de novo.

## Padrão técnico

**Vídeos (24):** MP4 (H.264), vertical ou 4:3, 720p, **6 a 10 segundos em loop perfeito** (o fim emenda no começo), **sem som**, até 1,5 MB cada. Ambiente de escritório ou home office, fundo claro e liso, luz natural. Cadeira firme **sem rodinhas** (ou encostada na parede), mesa firme e garrafa d'água fechada visível. Pessoas reais de idades, gêneros e corpos variados, com roupa de trabalho (social ou casual), sem foco em corpo "ideal". Mostre 2 ou 3 repetições em ritmo controlado. Grave também 1 repetição da **versão mais fácil** (opcional, para uma versão futura).

**Áudios:** MP3 mono, 64–96 kbps, voz animada e acolhedora (feminina ou masculina, sempre a mesma pessoa), com frases neutras em gênero, **sem trilha**, 0,2 s de silêncio no começo e no fim. Normalize para −16 LUFS. O nome do arquivo tem que ser **exatamente** o indicado.

Depois de gravar: coloque os vídeos em `videos/` e os áudios em `audio/`, mude `"usar_videos": true` e `"usar_mp3": true` no `config.json` e aumente a `VERSAO` no `sw.js`.

## 1. Vídeos dos movimentos

| # | Arquivo | Movimento | Grupo | O que mostrar | Atenção na gravação |
|---|---|---|---|---|---|
| 1 | `videos/p1-extensao-joelho.mp4` | **Extensão de joelho na cadeira** (nível 1 · Destravando) | Pernas | Na cadeira, costas no encosto, segure as laterais do assento. Estique uma perna até ficar reta, segure 2 segundos e desça devagar. Alterne. | Não trave o joelho com força. |
| 2 | `videos/p1-levantar-sentar.mp4` | **Levantar e sentar** (nível 1 · Destravando) | Pernas | Sente na beirada da cadeira, pés firmes no chão. Incline o tronco, apoie as mãos nas coxas e fique em pé devagar. Sente de novo com controle. | Use cadeira fixa, sem rodinhas. Se a sua tiver rodinhas, encoste o encosto na parede ou faça a versão mais fácil. Levante sempre devagar. |
| 3 | `videos/p1-flexao-parede.mp4` | **Flexão na parede** (nível 1 · Destravando) | Empurrar | De frente para a parede, a um braço de distância, mãos na altura do peito. Dobre os cotovelos aproximando o peito da parede e empurre de volta. | Piso que não escorrega. Corpo em linha reta. |
| 4 | `videos/p1-pressao-palmas.mp4` | **Pressão de palmas** (nível 1 · Destravando) | Empurrar | Na cadeira, costas retas. Junte as palmas na frente do peito, cotovelos abertos. Pressione uma mão contra a outra por 5 segundos, solte e repita. | Respire durante o esforço, não prenda o ar. |
| 5 | `videos/p1-retracao-ombros.mp4` | **Ombros pra trás** (nível 1 · Destravando) | Costas | Na cadeira, braços dobrados ao lado do corpo. Leve os cotovelos para trás aproximando as escápulas, segure 2 segundos e solte. | Ombros longe das orelhas, pescoço relaxado. |
| 6 | `videos/p1-w-parede.mp4` | **W na parede** (nível 1 · Destravando) | Costas | Em pé, costas e cabeça encostadas na parede. Braços abertos em W, cotovelos na altura dos ombros. Deslize os braços para cima e para baixo, sem tirá-los da parede. | Pare se sentir formigamento ou dor no ombro. |
| 7 | `videos/p1-mobilidade-ombros-pescoco.mp4` | **Solta ombros e pescoço** (nível 1 · Destravando) | Extra | Na cadeira, gire os ombros para trás 4 vezes. Depois incline a cabeça devagar para um lado, volte e incline para o outro. | Movimentos lentos. Nada de girar a cabeça em círculos rápidos. |
| 8 | `videos/p1-punhos-dedos.mp4` | **Punhos e dedos** (nível 1 · Destravando) | Extra | Estique os braços à frente. Abra e feche as mãos, depois gire os punhos para os dois lados. Termine puxando suavemente os dedos para trás, um braço de cada vez. | Alongue até sentir uma tensão leve, nunca dor. |
| 9 | `videos/p2-agachamento-mesa.mp4` | **Agachamento com apoio na mesa** (nível 2 · No ritmo) | Pernas | De frente para a mesa, mãos apoiadas na borda. Leve o quadril para trás como quem vai sentar, desça um pouco e suba. | Apoie as mãos numa mesa firme e pesada, que não deslize. Nunca em mesa com rodinhas. Joelhos apontando para a ponta dos pés. |
| 10 | `videos/p2-ponta-pes-mesa.mp4` | **Ponta dos pés** (nível 2 · No ritmo) | Pernas | Em pé, mãos levemente apoiadas na mesa. Suba na ponta dos pés, segure 1 segundo e desça devagar. | Apoie as mãos numa mesa firme e pesada, que não deslize. Nunca em mesa com rodinhas. |
| 11 | `videos/p2-flexao-parede-pausa.mp4` | **Flexão na parede com pausa** (nível 2 · No ritmo) | Empurrar | Como a flexão na parede, mas pare 2 segundos com o peito perto da parede antes de empurrar. | Piso que não escorrega. Barriga firme. |
| 12 | `videos/p2-desenvolvimento-garrafa.mp4` | **Garrafa pra cima** (nível 2 · No ritmo) | Empurrar | Na cadeira, segure a garrafa com as duas mãos na altura do peito. Empurre para cima até esticar os braços e desça devagar. | Garrafa bem fechada, de até 1 litro. Costas no encosto, sem arquear a lombar. |
| 13 | `videos/p2-remada-garrafa.mp4` | **Remada com garrafa** (nível 2 · No ritmo) | Costas | Em pé ao lado da mesa, apoie uma mão nela e incline o tronco um pouco à frente. Com a outra mão, puxe a garrafa até a cintura, levando o cotovelo para trás. Troque de lado na metade. | Apoie as mãos numa mesa firme e pesada, que não deslize. Nunca em mesa com rodinhas. Garrafa bem fechada, de até 1 litro. Costas retas. Mostre os dois lados. |
| 14 | `videos/p2-y-parede.mp4` | **Y na parede** (nível 2 · No ritmo) | Costas | De costas para a parede, braços em Y acima da cabeça, polegares para trás. Deslize os braços um pouco para baixo e volte ao Y. | Pare se sentir dor no ombro. |
| 15 | `videos/p2-alongamento-quadril.mp4` | **Alongamento da frente do quadril** (nível 2 · No ritmo) | Extra | Em pé, uma mão na mesa. Dê um passo à frente, deixe a perna de trás esticada e empurre o quadril levemente para a frente. Troque de lado na metade. | Apoie as mãos numa mesa firme e pesada, que não deslize. Nunca em mesa com rodinhas. Passo curto, sem forçar. Mostre os dois lados. |
| 16 | `videos/p2-respiracao-4-6.mp4` | **Respiração 4-6** (nível 2 · No ritmo) | Extra | Na cadeira, mão na barriga. Inspire pelo nariz contando até 4, solte pela boca contando até 6. Repita. | Se sentir tontura, volte a respirar normalmente. |
| 17 | `videos/p3-levantar-sem-maos.mp4` | **Levantar sem as mãos** (nível 3 · Expediente Forte) | Pernas | Na beirada da cadeira, braços cruzados no peito. Fique em pé sem usar as mãos e sente devagar. | Use cadeira fixa, sem rodinhas. Se a sua tiver rodinhas, encoste o encosto na parede ou faça a versão mais fácil. Levante sempre devagar. |
| 18 | `videos/p3-avanco-mesa.mp4` | **Avanço parado com apoio** (nível 3 · Expediente Forte) | Pernas | Uma mão na mesa, um pé à frente e outro atrás. Dobre os dois joelhos descendo um pouco e suba. Troque de lado na metade. | Apoie as mãos numa mesa firme e pesada, que não deslize. Nunca em mesa com rodinhas. Joelho da frente não passa da ponta do pé. Mostre os dois lados. |
| 19 | `videos/p3-flexao-mesa.mp4` | **Flexão inclinada na mesa** (nível 3 · Expediente Forte) | Empurrar | Mãos na borda de uma mesa firme encostada na parede. Corpo em linha reta, dobre os cotovelos aproximando o peito da mesa e empurre. | Apoie as mãos numa mesa firme e pesada, que não deslize. Nunca em mesa com rodinhas. Mesa encostada na parede. Piso que não escorrega. |
| 20 | `videos/p3-flexao-parede-fechada.mp4` | **Flexão fechada na parede** (nível 3 · Expediente Forte) | Empurrar | Flexão na parede com as mãos próximas, cotovelos rentes ao corpo. | Ombros longe das orelhas. |
| 21 | `videos/p3-remada-garrafa-pausa.mp4` | **Remada com garrafa e pausa** (nível 3 · Expediente Forte) | Costas | Como a remada com garrafa, mas segure 2 segundos com o cotovelo atrás antes de descer. Troque de lado na metade. | Apoie as mãos numa mesa firme e pesada, que não deslize. Nunca em mesa com rodinhas. Garrafa bem fechada, de até 1 litro. Mostre os dois lados. |
| 22 | `videos/p3-w-sustentacao.mp4` | **W na parede com sustentação** (nível 3 · Expediente Forte) | Costas | W na parede, segurando 3 segundos em cima a cada repetição. | Pare se sentir dor no ombro. |
| 23 | `videos/p3-equilibrio-mesa.mp4` | **Equilíbrio numa perna** (nível 3 · Expediente Forte) | Extra | Ao lado da mesa, com a ponta dos dedos apoiada nela. Tire um pé do chão e fique 15 segundos. Troque de lado. | Apoie as mãos numa mesa firme e pesada, que não deslize. Nunca em mesa com rodinhas. Mantenha sempre um apoio por perto. Mostre os dois lados. |
| 24 | `videos/p3-rotacao-toracica.mp4` | **Rotação de tronco na cadeira** (nível 3 · Expediente Forte) | Extra | Na cadeira, braços cruzados no peito. Gire o tronco devagar para um lado, volte ao centro e gire para o outro. | Quadril parado. Gire só até onde for confortável. |

## 2. Áudios de cada movimento (48)

Para cada movimento: uma **apresentação** (tocada no início dos 30 s) e um **"A seguir"** (tocado no descanso anterior).

| Arquivo | Texto |
|---|---|
| `audio/mov-p1-extensao-joelho.mp3` | Extensão de joelho. Estica, segura dois segundinhos e desce devagar. Alterna. |
| `audio/prox-p1-extensao-joelho.mp3` | A seguir: Extensão de joelho na cadeira. |
| `audio/mov-p1-levantar-sentar.mp3` | Levantar e sentar. Tronco pra frente, mãos nas coxas, sobe devagar e senta com calma. |
| `audio/prox-p1-levantar-sentar.mp3` | A seguir: Levantar e sentar. |
| `audio/mov-p1-flexao-parede.mp3` | Flexão na parede. Peito vai até a parede e empurra de volta. Corpo retinho. |
| `audio/prox-p1-flexao-parede.mp3` | A seguir: Flexão na parede. |
| `audio/mov-p1-pressao-palmas.mp3` | Pressão de palmas. Aperta uma mão na outra, cinco segundos, e solta. Respira! |
| `audio/prox-p1-pressao-palmas.mp3` | A seguir: Pressão de palmas. |
| `audio/mov-p1-retracao-ombros.mp3` | Ombros pra trás. Aperta as escápulas como quem segura um lápis nas costas. Segura e solta. |
| `audio/prox-p1-retracao-ombros.mp3` | A seguir: Ombros pra trás. |
| `audio/mov-p1-w-parede.mp3` | W na parede. Costas na parede, braços em W, sobe e desce devagar. |
| `audio/prox-p1-w-parede.mp3` | A seguir: W na parede. |
| `audio/mov-p1-mobilidade-ombros-pescoco.mp3` | Solta ombros e pescoço. Gira os ombros pra trás e inclina a cabeça devagarinho pros lados. |
| `audio/prox-p1-mobilidade-ombros-pescoco.mp3` | A seguir: Solta ombros e pescoço. |
| `audio/mov-p1-punhos-dedos.mp3` | Punhos e dedos. Abre e fecha as mãos, gira os punhos. Quem digita o dia todo agradece. |
| `audio/prox-p1-punhos-dedos.mp3` | A seguir: Punhos e dedos. |
| `audio/mov-p2-agachamento-mesa.mp3` | Agachamento com apoio. Quadril pra trás, desce um pouquinho e sobe. |
| `audio/prox-p2-agachamento-mesa.mp3` | A seguir: Agachamento com apoio na mesa. |
| `audio/mov-p2-ponta-pes-mesa.mp3` | Ponta dos pés. Sobe, segura e desce devagar. É a bomba da circulação das pernas! |
| `audio/prox-p2-ponta-pes-mesa.mp3` | A seguir: Ponta dos pés. |
| `audio/mov-p2-flexao-parede-pausa.mp3` | Flexão na parede com pausa. Desce, segura dois segundos e empurra. |
| `audio/prox-p2-flexao-parede-pausa.mp3` | A seguir: Flexão na parede com pausa. |
| `audio/mov-p2-desenvolvimento-garrafa.mp3` | Garrafa pra cima. Empurra pro alto e desce devagar. A garrafa virou halter! |
| `audio/prox-p2-desenvolvimento-garrafa.mp3` | A seguir: Garrafa pra cima. |
| `audio/mov-p2-remada-garrafa.mp3` | Remada com garrafa. Puxa o cotovelo pra trás, aperta as costas. Na metade, troca de lado. |
| `audio/prox-p2-remada-garrafa.mp3` | A seguir: Remada com garrafa. |
| `audio/mov-p2-y-parede.mp3` | Y na parede. Braços em Y, desce um pouquinho e volta. |
| `audio/prox-p2-y-parede.mp3` | A seguir: Y na parede. |
| `audio/mov-p2-alongamento-quadril.mp3` | Alonga a frente do quadril, que passou a manhã inteira dobrado. Na metade, troca. |
| `audio/prox-p2-alongamento-quadril.mp3` | A seguir: Alongamento da frente do quadril. |
| `audio/mov-p2-respiracao-4-6.mp3` | Respiração quatro seis. Puxa o ar em quatro... solta em seis. A cabeça agradece. |
| `audio/prox-p2-respiracao-4-6.mp3` | A seguir: Respiração 4-6. |
| `audio/mov-p3-levantar-sem-maos.mp3` | Levantar sem as mãos. Braços cruzados, sobe devagar e senta com controle. |
| `audio/prox-p3-levantar-sem-maos.mp3` | A seguir: Levantar sem as mãos. |
| `audio/mov-p3-avanco-mesa.mp3` | Avanço parado. Desce um pouquinho e sobe. Na metade, troca a perna. |
| `audio/prox-p3-avanco-mesa.mp3` | A seguir: Avanço parado com apoio. |
| `audio/mov-p3-flexao-mesa.mp3` | Flexão na mesa. Corpo retinho, peito vai até a mesa e empurra. |
| `audio/prox-p3-flexao-mesa.mp3` | A seguir: Flexão inclinada na mesa. |
| `audio/mov-p3-flexao-parede-fechada.mp3` | Flexão fechada. Mãos pertinho, cotovelos colados no corpo. |
| `audio/prox-p3-flexao-parede-fechada.mp3` | A seguir: Flexão fechada na parede. |
| `audio/mov-p3-remada-garrafa-pausa.mp3` | Remada com pausa. Puxa, segura dois segundos e desce. Na metade, troca. |
| `audio/prox-p3-remada-garrafa-pausa.mp3` | A seguir: Remada com garrafa e pausa. |
| `audio/mov-p3-w-sustentacao.mp3` | W com sustentação. Sobe, segura três segundos e desce. |
| `audio/prox-p3-w-sustentacao.mp3` | A seguir: W na parede com sustentação. |
| `audio/mov-p3-equilibrio-mesa.mp3` | Equilíbrio. Um pé fora do chão, dedos na mesa. Na metade, troca. |
| `audio/prox-p3-equilibrio-mesa.mp3` | A seguir: Equilíbrio numa perna. |
| `audio/mov-p3-rotacao-toracica.mp3` | Rotação de tronco. Gira devagar pra um lado, volta, e pro outro. Coluna agradece. |
| `audio/prox-p3-rotacao-toracica.mp3` | A seguir: Rotação de tronco na cadeira. |

## 3. Falas fixas

| Arquivo | Texto | Quando toca |
|---|---|---|
| `audio/aquecimento-1.mp3` | Bora destravar! Na cadeira, costas retas. Marcha leve, levantando os joelhos alternados. | Início do aquecimento (0 s) |
| `audio/aquecimento-2.mp3` | Gira os ombros pra trás, bem devagar. | Aquecimento, 10 s |
| `audio/aquecimento-3.mp3` | Tira os olhos da tela e olha pra longe. Respira fundo. | Aquecimento, 18 s |
| `audio/cadeira-alerta.mp3` | Cadeira firme, sem rodinhas, ou encostada na parede? Então bora. | Antes de movimento com cadeira |
| `audio/levanta-devagar.mp3` | Levanta devagar. | Ao levantar da cadeira / movimentos de levantar |
| `audio/troca-lado.mp3` | Troca de lado! | Metade dos movimentos de um lado só |
| `audio/ultimo-descanso.mp3` | Última troca! Já já vem a respiração final. | Último descanso |
| `audio/desaquecimento-1.mp3` | Fechando. Na cadeira, puxa o ar pelo nariz e solta devagar pela boca. | Início do desaquecimento |
| `audio/desaquecimento-2.mp3` | Entrelaça as mãos e estica os braços pra frente, alongando as costas. | Desaquecimento, 10 s |
| `audio/desaquecimento-3.mp3` | Pronto. Pode voltar pro trabalho, agora destravado. | Desaquecimento, 20 s |
| `audio/a-seguir.mp3` | A seguir: | Não precisa gravar sozinho (já entra nos arquivos prox-*) |

## 4. Frases sorteadas

O número do arquivo segue a ordem da lista no `config.json` (01 = primeira frase).

### Metade dos movimentos (geral)

| Arquivo | Texto |
|---|---|
| `audio/durante-01.mp3` | Costas retas, ombro longe da orelha. |
| `audio/durante-02.mp3` | Respira! Reunião nenhuma é mais importante que oxigênio. |
| `audio/durante-03.mp3` | Isso! Sua coluna mandou um joinha. |
| `audio/durante-04.mp3` | Devagar e com controle. Não é corrida. |
| `audio/durante-05.mp3` | Ninguém tá olhando. E se tiver, chama pra fazer junto! |
| `audio/durante-06.mp3` | Barriga firme, postura de quem acabou de receber uma promoção. |
| `audio/durante-07.mp3` | Três minutos agora valem horas de costas felizes. |
| `audio/durante-08.mp3` | Se precisar, usa a versão mais fácil. Fazer é o que conta! |
| `audio/durante-09.mp3` | Mexer o corpo também é produtividade. |
| `audio/durante-10.mp3` | Pés firmes no chão, cabeça nas nuvens só por um minutinho. |

### Metade dos movimentos de levantar

| Arquivo | Texto |
|---|---|
| `audio/levantar-01.mp3` | Senta, levanta... a cadeira achou que ia descansar. |
| `audio/levantar-02.mp3` | Levanta devagar, que pressa já basta a do prazo. |
| `audio/levantar-03.mp3` | Sobe com calma, desce com classe. |

### Metade dos movimentos com objeto (garrafa, elástico...)

| Arquivo | Texto |
|---|---|
| `audio/objeto-01.mp3` | A garrafa virou halter. Hidratação e força num só objeto! |
| `audio/objeto-02.mp3` | Segura firme essa garrafa, mas sem apertar o ombro. |
| `audio/objeto-03.mp3` | Depois do exercício, um gole dessa garrafa vai bem. |

### Faltando 10 s

| Arquivo | Texto |
|---|---|
| `audio/dez-01.mp3` | Mais 10 segundos. O e-mail espera. |
| `audio/dez-02.mp3` | Só mais 10! Já dá pra sentir o corpo acordando. |
| `audio/dez-03.mp3` | Reta final: 10 segundinhos. |
| `audio/dez-04.mp3` | Dez segundos. Capricha, sem prender a respiração. |

### Início do descanso

| Arquivo | Texto |
|---|---|
| `audio/descanso-01.mp3` | Respira e se prepara pro próximo. |
| `audio/descanso-02.mp3` | Solta os ombros. |
| `audio/descanso-03.mp3` | Sacode as mãos, relaxa o rosto. |

### Tela final

| Arquivo | Texto |
|---|---|
| `audio/conclusao-01.mp3` | Pausa feita! Três minutos de pura força no batente |
| `audio/conclusao-02.mp3` | Corpo destravado. Pode voltar, agora com outra cara. |
| `audio/conclusao-03.mp3` | Sua coluna mandou dizer: obrigado! |
| `audio/conclusao-04.mp3` | Missão cumprida. A cadeira sobreviveu e você também. |
| `audio/conclusao-05.mp3` | Mais uma pausa no bolso. Que tal a próxima daqui a duas horas? |
| `audio/conclusao-06.mp3` | Feito! Um gole de água pra fechar com chave de ouro. |
| `audio/conclusao-07.mp3` | Pausa ativa: o único compromisso da agenda que dá energia. |
| `audio/conclusao-08.mp3` | Pronto. Agora sim dá pra encarar a próxima reunião. |

---

**Total:** 24 vídeos e 89 áudios (48 de movimentos, 10 falas fixas e 31 frases).
