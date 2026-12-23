1. Que valores de font-family, font-size e line-height o parágrafo .resumo herda nesta prática? Como o tamanho próprio de .apresentacao afeta o cálculo de sua altura de linha?

        O .resumo herda Arial, 1rem e line-height 1.6. Já .apresentacao usa 1.125rem, aumentando proporcionalmente a altura das linhas.

2. Por que a abreviação font pode remover um itálico anterior?

        Porque font redefine as propriedades omitidas para seus valores iniciais, incluindo o itálico.

3. Qual a diferença entre white-space, overflow-wrap e text-overflow? Cite a amostra em que aplicou cada uma.

        White-space controla espaços e quebras; overflow-wrap quebra palavras longas; text-overflow mostra reticências quando o texto é cortado.

4. O que mudou entre inline, block e inline-block nas dimensões das três amostras? Qual a diferença entre display: none e visibility: hidden?

        Inline não respeita largura e altura; block ocupa uma linha; inline-block respeita dimensões e permite compartilhar a linha. display: none remove o espaço; visibility: hidden mantém o espaço reservado.

5. Escolha sua sombra de cartão e identifique deslocamentos, desfoque, propagação e cor. Por que essa sombra não substitui a margem nem o foco de teclado?

        A sombra usa deslocamentos horizontal e vertical, desfoque, propagação e cor. Ela não substitui a margem, que cria espaçamento, nem o foco, que indica a navegação pelo teclado.

6. Qual alternativa de fonte depende de um serviço externo?

        A fonte remota, carregada pelo Google Fonts.

7. Quais arquivos precisam acompanhar a entrega quando se utiliza uma fonte local?

        O CSS, o HTML, o arquivo da fonte na pasta fonts/ e sua licença.

8. Por que tanto a fonte remota quanto a local precisam de uma fonte alternativa (fallback)?

        Porque, se a fonte principal falhar ou demorar a carregar, a alternativa mantém o texto legível.

9. Compare o título da amostra com reticências e o código longo que quebra. Explique em duas frases por que cada um usa uma solução diferente.

        O título usa reticências para esconder o excesso em uma linha limitada. O código usa overflow-wrap para quebrar a sequência longa e mostrar seu conteúdo completo.
