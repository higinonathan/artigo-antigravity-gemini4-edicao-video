# Tutorial completo: edição de vídeo automatizada do zero com Antigravity + Gemini 4

**Autor original:** Leaf Yeah! ([@leaf_sanren](https://x.com/leaf_sanren))  
**Publicado em:** 30 de novembro de 2026  
**Link original:** https://x.com/leaf_sanren/status/2127390179979850070

> "Como assim o Opus 5.5 é o melhor para editar vídeo? É porque ainda não aprenderam a usar o Gemini 4 direito. Texto completo com cerca de 5.000 caracteres, sem esconder nada, abrindo todo o processo."

![Capa do tutorial](midia/capa.jpg)

---

Usando o mesmo Gemini 4 para fazer vídeo, por que tem gente que entrega resultado com cara de filme animado enquanto outros saem parecendo um PowerPoint?

Nestas últimas duas semanas, editei dezenas de vídeos com o Gemini 4 Neon. O vídeo abaixo (`midia/tweet-01-video-1.mp4`), desde gerar o clipe até cortar, colocar censura no rosto, adicionar trilha sonora e gravar a tela, foi todo feito pelo Antigravity operando o programa de edição sozinho. Cinco cursores de IA arrastando arquivos na linha do tempo ao mesmo tempo, e eu nem encostei no mouse.

**Na parte de edição, o Gemini 4 Neon já consegue ir do começo ao fim: ele sabe operar o editor de vídeo, sabe programar motion graphics, sabe cortar vídeo falando para a câmera e, quando termina, ainda assiste ao próprio corte para caçar defeitos.**

Primeiro eu vou explicar por que ele consegue editar bem. Depois, vou abrir três jeitos de editar: edição automatizada no Editroom, vídeos de motion com Vibe Motion e talking-head com avatar digital no ritmo de internet. Em cada um deles eu passo por princípio, prática, exemplos e erros para evitar, e deixo no final da seção um prompt pronto para copiar e colar no seu agente.

### Índice
- 01 Ideia central: por que o Gemini 4 Neon consegue editar bem
- 02 Método 1: edição automatizada no Editroom, a maior ameaça ao CapCut
- 03 Método 2: Vibe Motion, 20 estilos de animação com uma frase
- 04 Método 3: talking-head com avatar digital, basta dar um vídeo de referência
- 05 Como escolher entre os três métodos
- 06 6 cuidados antes de começar (com comando de um clique)

---

## 01 Ideia central: por que o Gemini 4 Neon consegue editar bem

### Ele tem duas mãos
Antes de tudo, vale esclarecer uma confusão comum: o Gemini 4 Neon não gera vídeo do nada. Modelos como Veo e Seedance recebem uma frase e cospem imagem em movimento. O Neon é um modelo de linguagem grande, então o que sai dele é só texto e código.

Para editar vídeo, ele trabalha com duas mãos:
- **Escreve código para desenhar a tela.** Animações, legendas, adesivos e transições viram uma página web; depois um programa fotografa essa página 60 vezes por segundo e junta tudo num MP4. O framework que eu uso é o [HyperFrames](https://github.com/heygen-com/hyperframes), projeto open source da HeyGen feito exatamente para transformar páginas web em vídeo quadro a quadro.
- **Opera o software de edição.** Vídeo principal, B-roll e música de fundo (materiais que você já tem prontos) entram pela interface aberta do editor: ele importa, arrasta para as trilhas, corta, coloca transição e exporta.

Essas duas mãos o Opus e o Codex também têm. Onde o Neon abre vantagem de verdade é nos olhos.

### Os olhos dele são o diferencial: ele assiste ao vídeo direto
Quando modelos como Claude e Codex olham para um vídeo, eles primeiro fatiam tudo em várias capturas de tela e olham imagem por imagem. O que aconteceu entre uma captura e outra, eles não enxergam. Se a legenda entrou quicando ou deslizando, se a câmera aproximou ou afastou, em qual batida aconteceu o corte, fica tudo no chute.

A família Gemini lê o vídeo direto. Movimento, ritmo, deslocamento de câmera e a relação entre a frase falada e o que aparece na tela: ele entende tudo isso.

**O mais difícil na edição nunca foi mexer nas ferramentas, e sim enxergar onde está ruim.** O Neon juntou "colocar a mão na massa" e "assistir ao corte" dentro do mesmo modelo. Os três métodos a seguir se apoiam exatamente nisso.

### Por que o Neon
O Gemini 4 tem quatro versões: Neon, Carbon, Argon e Hydrogen. O @zjucat7 testou na prática: para escrever textos e roteiros o Carbon se sai melhor; para animação e motion graphics o Neon é mais forte. Editar vídeo é, no fundo, trabalho de ritmo visual e movimento, então neste guia inteiro eu uso o Neon.

---

## 02 Método 1: edição automatizada no Editroom, a maior ameaça ao CapCut

### Princípio: dar para a IA um controle remoto do editor
O [Editroom](https://github.com/robbietilton/Editroom) é um editor de vídeo gratuito e open source criado por Robbie Tilton. A interface lembra bastante a do CapCut: biblioteca de mídia, janela de prévia e linha do tempo com várias trilhas.

O que faz diferença nele é já vir com **MCP embutido. Pense no MCP como um controle remoto cheio de botões para a IA**: importar clipe, jogar na trilha, cortar, ajustar posição, inserir título, aplicar transição, exportar. Cada ação é um botão, são mais de 40 ao todo, e a IA aperta direto.

Vídeo de demonstração do autor: `midia/tweet-02-video-1.mp4` (https://x.com/robbietilton/status/2125248682710954080).

Tratamento de cor, variação de velocidade, transições, legenda automática palavra por palavra, busca de material pelo conteúdo da cena: tudo que um editor precisa está lá, e o aplicativo inteiro ocupa só 23 MB (o Premiere pede 6,95 GB).

Teve gente perguntando se isso é aquele esquema de Computer Use que tira print da tela e simula cliques de mouse. Não é. Ele aciona os comandos direto, rápido e sem errar o alvo. Os cursores que você vê na gravação de tela são apenas o Editroom desenhando visualmente o que a IA está fazendo.

Falando abertamente, a melhor parte desse método se resume a uma frase: **você explica em português claro como quer o vídeo, e ele aciona as ferramentas para montar.** No fim, o que ele te entrega é uma linha do tempo aberta. Se não gostou de algo, basta puxar com o mouse, igualzinho a continuar uma edição que você mesmo começou.

Mais uma observação minha: esse método exige menos do modelo. Como não precisa escrever código (é basicamente apertar comandos), na teoria qualquer agente que conecte em MCP consegue editar, sem nem precisar jogar o esforço do modelo no máximo. A vantagem do Neon aqui é assistir aos clipes e saber exatamente que trecho entra em qual lugar.

### Na prática: dois passos para conectar
Primeiro passo: baixe o Editroom e deixe o aplicativo aberto (o MCP precisa do app rodando para aceitar conexão).

Segundo passo: mande este comando para o Antigravity:

```text
Conecte ao servidor MCP local do Editroom neste computador.
Use exatamente o comando abaixo para registrar um servidor MCP stdio chamado editroom:
"/Applications/Editroom.app/Contents/MacOS/Editroom" --mcp
Depois de registrar, verifique se o editroom está ativo e visível para uso.
```

Conectou? A partir daí é só descrever o que você quer.

### Exemplos que eu rodei, do simples ao completo
- **Comparativo lado a lado.** Vídeo original à esquerda, vídeo final à direita, título no topo e áudio duplicado do original no mudo. Ótimo para postar antes e depois no X.
- **Talking-head com várias trilhas.** Vídeo principal falando para a câmera, stickers animados, legendas com fundo transparente, música de fundo e efeitos sonoros: dezenas de camadas separadas, pedi para distribuir entre as trilhas V1 a V4 e A1 a A3 no tempo certo. Dez cursores arrastando juntos terminaram em 19 segundos.
- **Gerar + editar de ponta a ponta.** Primeiro o Antigravity chama outras ferramentas para gerar as cenas, depois entra no Editroom para censurar rostos, montar o comparativo, colocar música e gravar a tela. Tudo sem eu tocar no mouse.

Os 10 cursores são o Antigravity abrindo 10 conexões simultâneas, cada uma cuidando de algumas trilhas. O Editroom pinta um cursor de cada cor para cada conexão, dando a impressão de 10 IAs trabalhando juntas na mesma mesa.

Esses três foram só o que eu testei. Com os mais de 40 comandos disponíveis, você pede e ele combina: corte seco removendo silêncios, troca de cena na batida da música, título em cada bloco ou ajuste de cor em lote.

### Erros para evitar
- **Erro de transição "Nothing ends where this clip starts":** faltou 1 frame para o fim de um clipe encostar no início do outro. Peça para alinhar cada duração em números inteiros de frames (em 24 fps, usar 2,5 s ou 4 s exatos).
- **Imagem sumiu da tela e ficou preta:** o parâmetro de posição usa proporção, não pixels. Zero é o centro, `-0.25` é o centro da metade esquerda e `0.25` é o centro da metade direita.
- **Abriu cheio de trilhas vazias:** o Editroom restaura automaticamente o último projeto. Antes de começar, peça para fechar o Editroom, mover a pasta de recuperação para fora e abrir de novo.
- **Clipe sumiu na mesma trilha:** se a duração real do arquivo for 1 frame maior do que a marcada na timeline, os clipes colidem. Peça para medir a duração exata de cada arquivo antes e informar esse tempo ao posicionar.
- **Vários cursores inserindo vídeos com áudio ao mesmo tempo geram falhas no som:** para garantir áudio limpo, extraia o som separado e coloque em uma trilha de áudio própria.
- **Acabamento um pouco grosso:** na primeira vez que mandei editar um avatar digital, ficaram alguns buracos vazios no meio da trilha principal, algo que eu não gosto. Como ele entrega a timeline aberta, bastou arrastar dois clipes na mão e estava resolvido.

### Prompt pronto para levar
```text
Conecte ao MCP local do Editroom (comando acima). Em seguida, leia todos os arquivos dentro de <pasta-de-materiais> e edite seguindo estas instruções: <descreva em português direto como quer o vídeo, por exemplo: vídeo principal na V1 sem pausas longas nem repetições; título grande para cada palavra-chave; BGM na A2 baixando o volume quando a pessoa falar>.
Abra 5 clientes MCP simultâneos dividindo o trabalho entre as trilhas. Antes de posicionar, meça a duração real de cada clipe e alinhe os encontros das transições em frames inteiros. Quando terminar, dê play do início para eu assistir e não exporte ainda, porque quero fazer ajustes manuais.
```

---

## 03 Método 2: Vibe Motion, 20 estilos de animação com uma frase

Vídeo da parede de 20 estilos: `midia/video-04.mp4`.  
Vídeo da réplica das 4 técnicas: `midia/tweet-03-video-1.mp4` (https://x.com/leaf_sanren/status/2126625397966352487).

### Princípio: o mesmo modelo muda de visual quando muda o jeito de desenhar
"Vibe Motion" é um termo que vi num vídeo do @zjucat7, parecido com a ideia de Vibe Coding: você só diz que efeito quer ver na tela e deixa o código inteiro nas mãos da IA.

Cada quadro de um vídeo de motion é desenhado por código. Trocando o jeito de desenhar, você troca o acabamento visual:
- **Canvas 2D:** uma prancheta na página web para traçar linhas, círculos, cores e texto. Pixel art, ilustração chapada e gráficos de dados saem daqui.
- **Elementos web:** botões, cartões, textos e ícones com física de mola. Fica ótimo em vídeos de interface de produto e apresentações comerciais.
- **3D:** modelos, luzes e câmera montados em código, com a câmera entrando na cena ou girando em volta do objeto.
- **Efeitos de placa de vídeo (shaders):** brilho, partículas, refração de vidro e granulação de filme.

O detalhe curioso: na parede de 20 estilos, aqueles prismas, o globo terrestre e os cacos de vidro que parecem 3D foram todos calculados por fórmulas matemáticas num canvas 2D. Como meu notebook só tem 8 GB de memória RAM, abrir vários canvas 3D reais travaria a máquina, então o próprio modelo trocou a abordagem. No vídeo das quatro colunas aconteceu algo parecido: elas imitam o visual de Python, Motion Canvas, Three.js e Blender, mas suspeito que ele nem chegou a rodar Three.js ou Blender de fato, só reproduziu a estética de cada um em código.

**Você não precisa decorar o nome técnico desses métodos. Basta saber que esses estilos existem e dizer qual visual quer.**

### Na prática: cinco passos no Antigravity CLI
Aprendi a base desse fluxo assistindo ao tutorial do @zjucat7 (https://v.douyin.com/oqIydHnUH94/). Eu faço o processo todo pelo Antigravity CLI por três motivos:
- **Você acompanha tudo ao vivo.** Cada ferramenta chamada, cada arquivo editado e o número do frame sendo renderizado passam na tela do terminal. Se travar, você percebe na hora em vez de ficar esperando no escuro.
- **Aguenta tarefas longas.** Criar um vídeo de motion envolve escrever código, renderizar, assistir e corrigir por várias rodadas. No terminal, junto com o comando de atalho que deixei no fim do artigo, você dispara e deixa rodar.
- **Um vídeo por pasta.** Arquivos brutos, código e vídeo pronto ficam no mesmo diretório. Salvando cada versão no git, basta uma frase para voltar a qualquer etapa anterior.

Meus cinco passos:
1. **Escolha uma referência visual.** Um vídeo de animação que você curte ou um repositório open source de motion. Mostrar referência funciona muito melhor do que tentar explicar tudo em texto.
2. **Peça a primeira versão.** Entregue a referência junto com o básico: tema, duração e formato (horizontal ou vertical).
3. **Assista e peça ajustes.** Os problemas mais comuns na primeira versão são texto pequeno demais, câmera parada demais e movimento engasgado. Diga direto o que incomodou.
4. **Gostou? Salve e limpe o contexto antes da próxima etapa.** Peça um commit no git e rode `/clear` para não carregar a conversa do visual para a fase seguinte.
5. **Coloque som.** Instale a sound skill do `vibe-motion` (somente na pasta do projeto atual). Ele mesmo procura efeitos sonoros em bibliotecas abertas e monta uma trilha de fundo.

### Repositórios open source para usar como base
- **vibe-motion/skills** (2.059 stars): https://github.com/vibe-motion/skills
- **heygen-com/hyperframes-launches** (704 stars): https://github.com/heygen-com/hyperframes-launches
- **Vincentwei1021/video-shotcraft** (23 mil stars): https://github.com/Vincentwei1021/video-shotcraft
- **Motion Face**: https://motionface.cc/

### Exemplo real: ele assistiu e corrigiu o próprio erro
Na primeira versão da parede com 20 estilos, o modelo renderizou, tirou alguns prints para conferir e achou 3 problemas sozinho: as letras finais da palavra grande "KEYFRAMES" estavam batendo na caixa vermelha à direita; depois do zoom, o cursor do mouse ficou parado bem no canto do cartão tampando a arte; e um dos quadros saiu em branco no instante da captura. Ele mesmo arrumou tudo (`midia/imagem-03.jpg`).

São detalhes pequenos olhando isolado, mas são exatamente eles que entregam "vídeo feito por IA". Colocar no prompt "antes de entregar, tire prints para conferir você mesmo" já resolve quase tudo.

### Erros para evitar
- **Renderize um vídeo por vez e evite abrir vários canvas 3D.** Em computadores com pouca RAM, avise logo: "desenhe em canvas 2D".
- **Animações em loop podem cair num frame vazio na hora do print.** Peça para checar se cada quadro tem conteúdo visível no momento da captura.
- **Texto pequeno, câmera travada e movimento engasgado:** esses são os três defeitos mais frequentes da primeira versão. Olhe para eles primeiro na revisão.
- **Improviso livre tem limite de gosto.** A parede de 20 estilos ficou correta tecnicamente, mas com cores carregadas e informação demais. Quando quiser uma estética específica, entregar um repositório ou vídeo de referência rende muito mais do que tentar descrever.

### Prompt pronto para levar
```text
Crie com HyperFrames um vídeo de motion graphics de <duração> segundos, formato <proporção, ex: 16:9 ou 9:16>, sobre o tema <tema>.
Referência visual: <URL do repositório ou caminho do vídeo de referência>. Analise primeiro paleta de cores, enquadramento e ritmo das animações, e reproduza esse padrão visual.
Meu computador tem pouca memória RAM, então priorize canvas 2D e não abra múltiplos canvas 3D.
Antes de renderizar a versão final, tire capturas nos momentos-chave e confira se há texto vazando ou batendo em outros elementos, frames em branco ou fonte pequena demais. Corrija tudo e só então gere o MP4 final.
Por último, instale a sound skill do vibe-motion apenas na pasta deste projeto e adicione efeitos sonoros e BGM.
```

---

## 04 Método 3: talking-head com avatar digital, basta dar um vídeo de referência

### Antes, cada estilo exigia montar uma esteira inteira
Para fazer a IA editar vídeos falando para a câmera com ritmo de internet, antes a gente montava uma pipeline inteira na unha, como no projeto open source [SeeCut](https://github.com/YeJe-cpu/SeeCut).

Foram dias juntando boas ideias de vários lugares para ensinar um único estilo de edição para a IA: qual frase pedia cartão, quando entrava texto grande, quais cores usar, onde ficava a legenda, tudo escrito em regras fixas. Funcionava bem, mas só sabia fazer aquele estilo.

### Agora basta mostrar um vídeo de referência
Desta vez, eu queria editar no estilo revista comercial do Gouge (@pyang1235005). Os vídeos dele são editados na mão mesmo, com nível de entrega de campanha paga. Eu não escrevi regra nenhuma: joguei o vídeo dele (`midia/tweet-04-video-1.mp4`) direto para o Neon.

O material que eu queria editar era um avatar digital de 18 segundos feito na HeyGen, com o meu rosto e voz sintética. O arquivo bruto era só eu olhando para a câmera e falando, sem nada na tela.

Comparação lado a lado (em cima o vídeo original do Gouge, embaixo o corte feito pelo Neon): `midia/imagem-05.jpg`.

Em 18 segundos, ele trocou de cena 6 vezes. Legendas, stickers, B-roll, efeitos sonoros e música de fundo: fez tudo sozinho.

**Aviso importante:** aqui ele replica o estilo e o ritmo, não quadro por quadro. O que ele absorveu foi: que tipo de frase pede que tipo de visual, de quantos em quantos segundos trocar de cena, e quais cores e texturas usar.

### Princípio: ele transformou o vídeo de referência em regras
Depois de assistir ao vídeo do Gouge, o próprio Neon extraiu estas diretrizes:
- Usar só 3 cores principais: amarelo-mostarda, azul-marinho escuro e vermelho-telha.
- Frases irônicas ou de crítica entram com colagem de jornal reticulada sobre fundo amarelo, com cadência travada estilo stop-motion.
- Frases de comparação entram sobre fundo azul-marinho, duas telas inclinadas (em cima e embaixo) e um "VS" no meio.
- Virada de capítulo toma a tela inteira em vermelho com um número gigante "01".
- Quando a pessoa está na câmera, o quadro fica limpo e qualquer adesivo entra na altura do peito, sem tampar o rosto.

Para o efeito de colagem no fundo amarelo, o próprio Gouge liberou o código aberto numa skill ([gbro-collage-broll](https://github.com/pyang5166/gbro-collage-broll)), e o Neon também leu a estrutura dela.

**O que antes exigia escrever uma skill inteira de regras, agora ele assiste uma vez e destrincha sozinho.**

### Na prática: quatro etapas
1. **Alinhamento na linha do tempo.** Converta a fala em marcações palavra por palavra com precisão de milissegundos.
2. **Planilha de decupagem visual.** Peça para ele atuar como diretor e quebrar cada frase em uma tabela de cenas (início e fim, palavra-gatilho, A-roll ou B-roll, visual e efeito sonoro). Revise a tabela antes de renderizar.
3. **Montagem do projeto.** Execute cena por cena seguindo a tabela, mantendo o vídeo bruto no player nativo do HyperFrames para preservar sincronia labial.
4. **Revisão assistindo ao corte.** Tire um print de cada cena para caçar erros (exemplo do carimbo vermelho corrigido em `midia/imagem-02.jpg`).

### Erros para evitar
- **Sincronize na palavra-chave, não no começo da frase.**
- **Não transforme o vídeo bruto em sequência de imagens.**
- **Print parado não mostra engasgo nem áudio atrasado.** Assista ao MP4 final inteiro.
- **Pode ficar parecido demais com a referência.** Troque paleta e elementos pelos seus quando for manter um canal fixo.

### Prompt pronto para levar
```text
1. Use faster-whisper para transcrever <fala.mp4> palavra por palavra com precisão de milissegundos. Todos os cortes, textos na tela e efeitos sonoros devem bater no instante exato em que a palavra-chave é falada.
2. Assista ao vídeo de referência <referencia.mp4> e transforme o estilo dele em regras claras: quantas cores usa, qual visual entra para cada tipo de frase, onde ficam legendas e stickers e qual é o ritmo de cortes.
3. Com a transcrição e as regras em mãos, monte uma Tabela de Decupagem Visual: alterne câmera cheia (A-roll) e B-roll a cada 2 a 3,5 segundos, sem repetir mais de 2 cenas seguidas do mesmo tipo; não cubra o rosto com adesivos nas cenas de câmera; defina o efeito sonoro de cada corte e ênfase. Me mostre a tabela antes de construir.
4. Seguindo a tabela, monte no HyperFrames em 1080x1920 a 60 fps (vertical). Reproduza o vídeo original pelo player nativo para manter a sincronia labial; pegue um frame do meu rosto de frente, recorte o fundo (recorte de retrato do macOS) e aplique textura reticulada de jornal.
5. Não me entregue a primeira versão direto: tire um print de cada cena e confira texto vazando, elementos se sobrepondo, rosto tampado ou bordas pretas. Corrija e gere o MP4 final, depois assista do início ao fim para confirmar áudio e vídeo sincronizados. Finalize com efeitos sonoros e BGM baixando o volume durante a fala.
```

---

## 05 Como escolher entre os três métodos

Infográfico original: `midia/imagem-06.jpg`.

1. **Editroom automatizado (Entrega timeline):** edita no software e você continua ajustando. Ideal para montar vários clipes, comparativos e talking-head com várias trilhas quando você quer dar o acabamento manual.
2. **Vibe Motion (Entrega MP4):** todo o visual é desenhado em código (HyperFrames / Remotion). Ideal para aberturas, peças de B-roll, vídeos promocionais e peças de impacto.
3. **Talking-head com ritmo (Entrega MP4):** entra o vídeo bruto, saem legendas, stickers, B-roll e efeitos sonoros. Para mudar o estilo, basta trocar o vídeo de referência.
4. **Combinando os três:** faça as peças de motion no 02, corte o talking-head no 03 e alinhe tudo no Editroom (01) para dar só a revisada final.

---

## 06 6 cuidados antes de começar (com comando de um clique)

Infográfico original: `midia/imagem-01.jpg`.

1. **Escolha o modelo Neon:** Carbon é melhor para texto, Neon é mais forte para motion e edição.
2. **Comece no nível High:** rascunho em High, versão final em XHigh.
3. **Renderize um vídeo por vez:** até Mac com 8 GB de RAM exporta 1080p a 60 fps, mas renderizar dois ao mesmo tempo estoura a memória.
4. **Troque de etapa com `/clear`:** limpe o contexto antes de passar do visual para o áudio.
5. **Instale skills só no projeto:** não instale globalmente para não carregar em projetos que não são de vídeo.
6. **Salve cada passo no git:** aprovou uma versão, faça commit para poder voltar atrás em uma frase.

### Atalho no terminal
```bash
echo "alias neon='agy --model gemini-4-neon-high --dangerously-skip-permissions'" >> ~/.zshrc && source ~/.zshrc
```

**Atenção:** no modo automático ele edita arquivos e roda comandos sem pedir confirmação. Crie uma pasta separada só para os seus vídeos e use o atalho apenas lá dentro.

---

## Por fim

Olhando de volta para os três métodos, no fundo todos giram em torno da mesma ideia.

No Editroom, ele precisa entender os clipes para saber onde encaixar cada um. No motion graphics, ele olha um repositório ou vídeo para desenhar igual. No talking-head, ele assiste ao vídeo do Gouge uma vez e monta o estilo inteiro.

**O que você mostra para ele vira o que ele entrega.** Um prompt gigante nunca bate jogar um bom vídeo de referência na mesa.

Por isso, hoje na edição, o que mais vale não é saber todos os atalhos do CapCut, e sim ter repertório visual: saber o que fica bonito, encontrar boas referências e dar a última conferida no corte.

O resto, deixa com o Neon.
