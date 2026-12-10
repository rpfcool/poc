# Gerenciamento ágil acessível: prova de conceito

Protótipo web que traduz artefatos visuais de gerenciamento ágil, um quadro Kanban e os gráficos de Burndown e de Velocity, para operação por teclado e por leitor de telas.

**Instância executável:** https://rpfcool.github.io/poc/

---

## Contexto

Este software é o artefato construído na dissertação de mestrado *Gerenciamento ágil acessível: traduzindo artefatos visuais para profissionais com deficiência visual*, do Programa de Pós-Graduação em Computação Aplicada da Universidade Tecnológica Federal do Paraná.

Métodos ágeis apoiam-se em artefatos que comunicam pelo arranjo espacial. Um quadro Kanban informa a situação do item, a carga de cada coluna e a localização do gargalo sem que nada disso esteja escrito. Quem usa leitor de telas recebe a interface linearizada, uma informação de cada vez, e apenas o que estiver descrito no código. O gesto central, arrastar um cartão entre colunas, não existe sem mouse, e os atributos que a especificação WAI-ARIA previa para comunicá-lo foram depreciados sem substituto equivalente.

O protótipo investiga como traduzir essa manipulação espacial em interação linear sem perda de contexto e sem verbosidade desnecessária.

## O que o protótipo implementa

Sete diretrizes de design derivadas da pesquisa, todas apoiadas em HTML semântico e na especificação WAI-ARIA:

1. Dissociação entre o contêiner estrutural e o elemento de controle, preservando ao mesmo tempo a semântica de coleção e a de interação.
2. Caminho por teclado equivalente ao caminho por ponteiro, sem suprimir a manipulação direta.
3. Anúncio, a cada transição, da coluna de destino, da posição ocupada e do total de itens.
4. Exposição da carga da coluna no próprio nome acessível da coluna.
5. Restauração programática do foco após a mutação do DOM.
6. Uma parada de foco por unidade semântica nos gráficos, e não por primitiva gráfica.
7. Exposição de estado apenas quando o estado é pertinente.

O modelo de interação substitui o arrastar e soltar por um fluxo modal: o usuário ativa o modo de movimento com Enter ou Espaço, desloca o cartão com as setas direcionais e confirma ou cancela com Enter ou Escape. A manipulação direta por mouse permanece disponível.

## Avaliação

O artefato passou por dois ciclos de avaliação, descritos na dissertação.

O primeiro, analítico, combinou validação automatizada com WAVE e Axe DevTools e um Percurso Cognitivo adaptado sobre os registros de fala do leitor de telas NVDA, comparando o protótipo a uma ferramenta comercial de mercado.

O segundo, empírico, foi aprovado pelo Comitê de Ética em Pesquisa da UTFPR sob o parecer 8.649.218 e reuniu oito participantes: dois profissionais com deficiência visual usuários de NVDA, tratados como estudos de caso, e seis especialistas em métodos ágeis.

## Limitações conhecidas

Esta é uma prova de conceito, não uma ferramenta de produção. O código aqui publicado corresponde à versão submetida à avaliação e é mantido sem alterações funcionais, para preservar a correspondência com os registros de fala reportados na dissertação.

Três limitações estão documentadas e permanecem em aberto:

- A reancoragem de foco após a movimentação pode falhar, deixando o usuário sem referência da posição do cartão. A falha foi relatada por um participante no segundo ciclo.
- A marcação de prioridade depende exclusivamente de cor no canal visual, o que viola o critério de sucesso 1.4.1 das WCAG. A informação está disponível no rótulo acessível, de modo que a barreira não atinge quem usa leitor de telas, e sim quem tem baixa visão ou alteração na percepção de cores.
- O gráfico de Burndown não expõe, no canal auditivo, a série de trabalho ideal nem o saldo em relação à série real.

O protótipo também não implementa múltiplos projetos, responsável, prazo, impedimento ou comentários, elementos deliberadamente fora do escopo.

## Executar localmente

Requer Node.js.

```sh
npm install
npm run dev
```

Para gerar a versão de produção:

```sh
npm run build
```

## Ambiente de avaliação

A avaliação foi conduzida em Microsoft Windows 11 Pro, navegador Google Chrome e leitor de telas NVDA. Por basear-se em padrões abertos, o protótipo não depende de sistema operacional ou de navegador específico, mas o comportamento em outros leitores de telas não foi verificado.

## Tecnologias

Vue.js 3, Vite, HTML semântico e WAI-ARIA. Sem dependências de bibliotecas de componentes ou de acessibilidade.

## Autoria

Rodrigo Perez Furtado, com orientação de Laudelino Cordeiro Bastos e coorientação de Maria Cláudia Figueiredo Pereira Emer. Programa de Pós-Graduação em Computação Aplicada, Universidade Tecnológica Federal do Paraná, Curitiba.

## Licença

Distribuído sob a Licença MIT. Consulte o arquivo [LICENSE](LICENSE).
