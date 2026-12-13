# Gabarito Bottons de Coração

Ferramenta gratuita para montar artes de bottons de coração e preparar folhas A4 para impressão e corte. Feita para a comunidade de produtores de bottons e materiais personalizados.

**Versão atual · Beta 0.13.10**  
**Compatibilidade ·** Prensa manual Mecolour, série DC 108, com matriz de coração de **57 × 53 mm**.

![Folha A4 organizada com seis bottons e duas artes diferentes, painel de peças e botões de resolução](docs/imagens/folha-a4.webp)

[Guia rápido](#guia-rápido) · [Funcionalidades](#funcionalidades) · [Do arquivo à peça pronta](#do-arquivo-à-peça-pronta) · [Guias do gabarito](#guias-do-gabarito) · [Ajuda e feedback](#ajuda-e-feedback) · [Termos de uso](#termos-de-uso) · [Últimas atualizações](#últimas-atualizações)

## Guia rápido

1. Abra o app pelo GitHub Pages e clique em **＋ Novo botton**. Dê um nome ao arquivo e escolha **Corte pela Silhouette** (com sangria) ou **Corte manual** (com aproveitamento da folha para tesoura).
2. Em **Arte → Carregar arte**, abra uma imagem, SVG ou PDF. Também dá para colar uma imagem com `Ctrl + V` ou começar do zero com texto, cor ou padrão.
3. Posicione a arte e acompanhe as guias. Deixe o assunto principal dentro da área segura e, no modo Silhouette, estenda o fundo até a sangria.
4. Escolha a quantidade de cópias digitando o número ou usando os botões **−** e **+**. Clique em **Enviar para impressão**. O envio exige conteúdo visível na composição. Na aba **Impressão**, confira a disposição das peças na folha e escolha **600 dpi (padrão)** ou **800 dpi (qualidade)**.
5. Para conferir a escala antes de gastar material, clique em **Folha de teste**. Imprima o PDF em tamanho real (100%) e meça a régua impressa, que deve ter **50 mm**.
6. Use **Imprimir** para impressão direta ou **Exportar** para baixar a folha. Para continuar editando outro dia, escolha **Arquivo → Salvar** e guarde o arquivo `.btz`.

<details>
<summary>Ver as telas de início e configuração</summary>

![Tela inicial com Novo botton, Abrir, Recuperar rascunho e Recentes](docs/imagens/tela-inicial.webp)

Na tela inicial, **Novo botton** começa um arquivo. **Abrir** carrega um trabalho salvo.

![Janela Novo botton com nome do arquivo e seleção dos modos Silhouette e manual](docs/imagens/novo-botton.webp)

Escolha **Corte pela Silhouette** para trabalhar com sangria ou **Corte manual** para preparar a folha para tesoura.

</details>

## Funcionalidades

A versão 0.11.5 já permitia importar artes, ajustar o encaixe, escolher o corte, organizar cópias e imprimir ou exportar em PNG, JPEG e PDF. A versão atual amplia esse fluxo com edição em camadas, arquivos de trabalho recuperáveis e novos recursos de produção.

### Arquivos, recentes e recuperação

- **Abrir** carrega um arquivo de trabalho `.btz`. Em **Recentes**, clique na miniatura para reabrir ou no **×** para retirar a entrada do histórico.
- **Arquivo** reúne o nome do arquivo, **Abrir**, **Salvar** e **Salvar uma cópia**. Na tela de impressão também há um botão para salvar uma cópia sem sair da folha.
- Ao voltar ao início com alterações pendentes, o app oferece a opção de salvar. Se uma sessão for interrompida e houver um rascunho disponível, use **Recuperar rascunho** na tela inicial. O rascunho fica nos dados locais do navegador. Guarde o `.btz` para levar o trabalho a outro computador ou preservá-lo ao limpar esses dados. Se ocorrer uma falha temporária ao carregar uma imagem, o aplicativo tenta novamente. Se a falha persistir, informa a camada afetada e interrompe a abertura para evitar uma composição incompleta.
- **Importar de outro arquivo**, disponível em **Arte** e **Impressão**, permite reunir trabalhos salvos em uma mesma folha, preservando as camadas editáveis das artes importadas.

### Edição em camadas

![Composição da Sailor Moon ampliada a 259%, com guias e painel de camadas](docs/imagens/editor-camadas.webp)

| Quero… | Como fazer |
|---|---|
| Criar ou organizar camadas | Abra **Posição**. No rodapé, os cinco ícones criam texto, imagem, degradê, cor sólida e padrão. Arraste uma camada na lista para reordenar e dê dois cliques no nome para renomear. |
| Trabalhar com várias peças da composição | Use **Selecionar várias**, escolha as camadas e clique em **Agrupar** (`Ctrl + G`). Use o cadeado para proteger uma camada ou grupo e selecionar o que estiver por baixo na arte. Para separar, use `Ctrl + Shift + G`. |
| Misturar cores e texturas | Em **Posição**, selecione a camada e ajuste **Opacidade** e **Modo de mesclagem**. Há 33 modos, incluindo Multiplicar, Tela, Sobrepor e Luz suave. Experimente aplicar um padrão sobre uma cor de fundo e reduzir sua opacidade. |
| Alinhar ou espelhar | Use **Alinhar e distribuir** para escolher a referência de alinhamento. O menu flutuante da seleção dá acesso rápido a duplicar, bloquear e espelhar na horizontal ou vertical. |
| Compor um texto | Em **Texto**, ajuste fonte, tamanho, espaçamento entre letras e linhas, curvatura, contornos e sombra. Dê dois cliques no texto sobre o gabarito para editar diretamente ou use a caixa de texto lateral. |
| Alternar maiúsculas e minúsculas | Na ferramenta **Texto**, use o ícone de caixa alta. Quando marcado, o texto fica em maiúsculas. Ao desmarcá-lo, o texto é convertido em minúsculas e você pode digitar novamente as maiúsculas desejadas. |
| Criar fundos | Em **Cor**, escolha uma cor, use o conta-gotas ou reutilize cores do design. Em **Degradê**, ajuste as paradas de cor e o ângulo. Em **Padrões**, escolha uma miniatura e ajuste cores, tamanho e rotação. Cada camada memoriza os ajustes de cada estampa visitada, inclusive ao salvar e reabrir o arquivo. |
| Usar formas e molduras | **Elementos** insere formas com preenchimento e contorno. **Molduras** recebe uma imagem dentro da forma. Arraste a imagem até a moldura e dê dois cliques para ajustar o enquadramento. |
| Recortar ou retocar uma imagem | Selecione uma imagem desbloqueada e abra **Cortar imagem**. Escolha corte livre, quadrado (1:1) ou proporcional à imagem. Arraste as alças para redimensionar, arraste o centro para mover e clique em **Aplicar corte**. Para apagar trechos manualmente, use **Borracha**. |

<details>
<summary>Ver um exemplo de padrão personalizado</summary>

![Padrão diagonal coral aplicado no gabarito e galeria de padrões clássicos, xadrezes e florais](docs/imagens/padroes.webp)

</details>

O controle de zoom amplia a visualização para ajustes finos. A prévia adapta sua resolução ao zoom e à densidade da tela, com um limite de memória para manter a edição leve. Ao clicar novamente na arte, a barra de zoom se recolhe. As guias também podem ser ocultadas em conjunto.

### Qualidade das artes e importação vetorial

- Abra um SVG em **Carregar arte** ou cole diretamente do Illustrator com `Ctrl + V`. Quando o navegador disponibiliza o SVG e uma imagem rasterizada, o aplicativo prioriza o SVG.
- O SVG original é preservado no arquivo `.btz` e utilizado na renderização, inclusive após recortes. Ajustes de pixels e borracha exigem rasterização.
- Para imagens rasterizadas, o editor informa a resolução efetiva em PPI no tamanho atual da camada. O resumo de encaixe também verifica a resolução das camadas visíveis e indica a imagem com menor densidade quando ela está abaixo da resolução escolhida para impressão. Camadas ocultas ou com opacidade zero ficam fora dessa análise. Imagens de baixa resolução não ganham detalhes apenas por serem impressas a 600 ou 800 dpi.
- Os ajustes de cor e a borracha preservam a resolução original de imagens dentro do limite de 32 megapixels e 8.192 pixels por lado. Quando há redução, o painel distingue as dimensões originais das dimensões em uso. O histórico de desfazer adapta sua quantidade de etapas ao consumo de memória das edições em pixels.
- Se o navegador disponibilizar somente PNG ou outra imagem em pixels na colagem, exporte o SVG pelo Illustrator e importe o arquivo diretamente para preservar o vetor. Imagens rasterizadas incorporadas a um SVG dependem da própria resolução. A folha final é renderizada em pixels na resolução de saída escolhida.

### Fontes do sistema

Em **Texto**, clique em **Carregar fontes do sistema** e autorize o acesso quando o navegador solicitar. Escolha uma fonte na lista disponibilizada.

A disponibilidade desse recurso depende do navegador e das permissões da página. Se a listagem de fontes locais estiver indisponível, use **Importar arquivo de fonte**, que aceita TTF, OTF, WOFF e WOFF2. Essa alternativa também é útil em navegadores como Firefox e Zen Browser. As fontes importadas manualmente ficam disponíveis durante a sessão. Guarde os arquivos de fonte para poder carregá-los novamente, se necessário.

Ao abrir um arquivo `.btz`, o app avisa quais fontes não foram encontradas no navegador. Em **Arte** ou **Impressão**, use **Importar** ao lado de cada nome e selecione o arquivo original da fonte. A prévia e as miniaturas da folha são atualizadas automaticamente. O `.btz` guarda a referência à fonte e não incorpora o arquivo de fonte. Antes de imprimir, confira o tamanho e o encaixe do texto. A detecção depende das fontes disponíveis ao navegador.

### Lotes, impressão e arquivos de corte

**Já tem várias artes prontas?** Use **Arte → Importar artes em lote** e selecione os arquivos de uma vez. Cada arquivo ocupa um espaço. O app cria as folhas A4 necessárias e mostra o progresso do lote. Ao importar um PDF, a primeira página é usada como arte.

**Quer reunir artes editáveis de projetos diferentes?** Em **Arte** ou **Impressão**, clique em **Importar de outro arquivo**, selecione um arquivo `.btz`, marque as artes desejadas nas miniaturas e clique em **Adicionar à folha**. Cada arte selecionada entra com uma cópia no próximo espaço livre. Use projetos compatíveis com o modo de corte atual. As artes já existentes são preservadas, e as importadas podem ser reeditadas pela aba **Impressão**.

Na aba **Impressão**, também é possível colar ou arrastar imagens diretamente para a folha. Cada arquivo entra com uma cópia no próximo espaço disponível e a edição aberta permanece preservada. Ao colar SVG, o vetor é mantido quando está disponível no navegador.

Na aba **Impressão**, ajuste as quantidades por peça usando os botões **−** e **+** ou digitando diretamente no número de cópias. Confirme com Enter ou clique fora do campo. Uma arte nova começa com pelo menos uma cópia. Uma arte já adicionada pode ficar com zero cópias, mantendo suas camadas disponíveis para edição. O limite de novas cópias é de 999 por arte. Clique em uma peça na folha e depois em outro espaço para trocar sua posição. Na seção **Resolução**, clique no botão desejado. A escolha é sincronizada com a impressão direta, a folha de teste e a exportação, e fica memorizada no navegador.

| Resolução | Folha A4 em pixels | Uso |
|---|---|---|
| **600 dpi (padrão)** | 4961 × 7016 | Produção de bottons em alta qualidade. |
| **800 dpi (qualidade)** | 6614 × 9354 | Artes detalhadas com resolução de origem suficiente. |

Em **Exportar**, escolha a folha, o formato e a resolução. O botão **Imprimir agora** respeita a seleção de folhas dessa janela. Durante a preparação, o app mostra o progresso e suspende temporariamente as alterações na folha. Páginas totalmente vazias são removidas do lote, preservando os espaços livres das páginas ocupadas.

![Janela Exportar folha com formatos PNG, JPEG, BMP e PDF, marcas da Silhouette e exportação de contornos em SVG](docs/imagens/exportar-folha.webp)

| Saída | Quando usar |
|---|---|
| **PNG / JPEG** | Uma imagem RGB da folha. PNG preserva detalhes sem perdas. JPEG permite escolher a qualidade. |
| **BMP** | Folha RGB de 24 bits sem compressão, com a resolução escolhida gravada no arquivo. Uma A4 a 600 dpi ocupa cerca de 104 MB e a 800 dpi, 186 MB (valores aproximados). |
| **PDF** | Uma folha ou todas em um arquivo. Permite RGB ou CMYK. A saída contém as artes rasterizadas na resolução selecionada. A saída CMYK usa DeviceCMYK sem perfil ICC. |
| **Exportar contornos de corte** | Baixa um **SVG A4 da folha selecionada**, em tamanho real, com uma curva por espaço ocupado. Use para levar os contornos ao seu software de corte. Baixe a folha impressa separadamente. |
| **Folha de teste** | PDF A4 com uma peça e uma régua de 50 mm para conferir a escala. |

**Silhouette:** ative as marcas de registro para o fluxo de leitura da máquina. O botão **Baixar arquivo de corte para Silhouette** abre o gabarito de corte. A exportação SVG é uma opção separada, gerada a partir das peças da folha atual. A importação e a sobreposição do SVG foram conferidas no Silhouette Studio. Para outras máquinas, configure o registro no software correspondente e valide o alinhamento antes de produzir o lote.

**Tesoura:** no modo manual, ative as linhas de corte se quiser um traço no papel. Ao imprimir pelo navegador, use A4, escala de 100% e margens “Nenhuma” para preservar o tamanho do gabarito.

## Do arquivo à peça pronta

### Confira a escala antes de imprimir o lote

Em **Impressão → Folha de teste**, gere o PDF com uma peça. Imprima em A4, em **tamanho real (100%)**, e confira com uma régua a distância entre o primeiro e o último traço. Ela deve ser de **50 mm**.

![PDF da folha de teste com arte da Sailor Moon, marcas de registro e régua de 50 mm](docs/imagens/folha-de-teste.webp)

### Imprima com as marcas e confira o corte

No modo Silhouette, use **Imprimir → Sim, com marcas**. Nas configurações do navegador, confira **A4**, **margens Nenhuma** e **escala 100%**. Antes de enviar o corte, confira se os contornos estão alinhados às posições das artes na folha. No corte manual, use as linhas de tesoura quando necessário.

### Conferência física do gabarito

As fotos abaixo mostram um botton de teste montado com as guias impressas de propósito, para visualizar como as áreas do gabarito se comportam na frente e na lateral da peça após a prensagem.

| Vista frontal | Vista lateral |
| :---: | :---: |
| <img src="docs/imagens/botton-teste-frente.webp" alt="Botton de teste Nerdverso montado, com guias amarela e verde visíveis na frente" width="320"> | <img src="docs/imagens/botton-teste-lateral.webp" alt="Vista lateral do botton de teste com a guia laranja na borda" width="320"> |

Essas guias são referências para a montagem da arte. Elas não aparecem normalmente na impressão final. Faça uma peça de teste para conferir o resultado com os seus equipamentos e materiais.

## Guias do gabarito

![Gabarito vazio com sangria, corte, risco, área segura e área visível marcados por cores](docs/imagens/guias-do-gabarito.webp)

| Guia | Significado |
|---|---|
| Vermelha | Sangria. Estenda o fundo até aqui no modo Silhouette. |
| Preta | Contorno de corte. |
| Laranja | Área de risco na montagem. |
| Amarela | Área segura para textos e detalhes importantes. |
| Verde | Referência da área visível do botton montado. |

## Arquivos e gabaritos

Na tela inicial, **Baixar gabaritos (PSD, AI e mais)** dá acesso aos modelos para Photoshop, Illustrator, Affinity Designer e CorelDRAW. Para editar dentro do Gabarito, salve o trabalho como `.btz`.

## Ajuda e feedback

Abra **Dicas** no editor para consultar as guias, as dicas de arquivo e os atalhos. Encontrou um problema na beta? Informe o navegador, a versão do app e os passos para reproduzir. O formulário também recebe sugestões e agradecimentos. [Enviar feedback](https://forms.gle/VfTTFaaRtmxwpC6M7)

## Tecnologias

HTML, CSS, JavaScript, SVG e Canvas. A aplicação está reunida em `index.html` e pode ser publicada no GitHub Pages.

Desenvolvido por **Nerdverso**.

## Termos de uso

### 1. Finalidade da aplicação

O Gabarito Bottons de Coração é uma aplicação gratuita, desenvolvida pela Nerdverso e disponibilizada à comunidade com a finalidade de auxiliar na criação, organização, impressão e preparação de artes para a fabricação de bottons personalizados.

A aplicação possui caráter auxiliar e encontra-se em fase beta de desenvolvimento.

### 2. Disponibilidade e funcionamento

A aplicação é disponibilizada em seu estado atual, podendo apresentar erros, limitações, instabilidades, incompatibilidades e comportamentos inesperados.

Embora sejam realizados testes e melhorias, a Nerdverso não oferece garantias adicionais de funcionamento ininterrupto, ausência de erros, compatibilidade universal ou adequação a todas as necessidades de produção.

### 3. Responsabilidade do usuário

Cabe ao usuário verificar a compatibilidade dos gabaritos com seus equipamentos, matrizes e insumos, assim como conferir as dimensões, configurações de impressão, resolução, posicionamento das artes, linhas de corte e demais parâmetros utilizados.

É responsabilidade do usuário operar corretamente suas impressoras, máquinas de corte, prensas e demais equipamentos, seguindo as orientações dos respectivos fabricantes. Confira também a gramatura, espessura e qualidade do papel, das películas e dos componentes metálicos utilizados.

Recomenda-se realizar testes individuais antes de iniciar produções em maior quantidade.

### 4. Limitação de responsabilidade

A Nerdverso não se responsabiliza por perdas, danos ou prejuízos decorrentes de erros de operação, configurações inadequadas, incompatibilidade de equipamentos, falhas de terceiros ou outras condições externas à aplicação, incluindo:

- Desperdício de papel, tinta, películas, componentes metálicos e demais insumos.
- Erros de impressão, dimensionamento, escala ou reprodução de cores.
- Falhas de corte, calibração e alinhamento.
- Erros de montagem, prensagem e acabamento.
- Utilização de equipamentos, matrizes ou insumos incompatíveis, inclusive papel com gramatura ou espessura inadequada.
- Alterações nos arquivos exportados por outros programas.
- Retrabalho, atrasos na produção e prejuízos financeiros.

Recomendamos realizar testes antes de iniciar qualquer produção em quantidade, conferindo as medidas e a compatibilidade dos materiais utilizados.

### 5. Armazenamento e preservação de arquivos

O usuário é responsável por salvar seus projetos, manter cópias de segurança e preservar seus arquivos de trabalho.

Dados armazenados localmente no navegador podem ser perdidos em decorrência de limpeza de dados, falhas do dispositivo, reinstalação do navegador ou outras circunstâncias externas.

Recomenda-se salvar regularmente os projetos no formato de trabalho disponibilizado pela aplicação.

### 6. Propriedade intelectual

O usuário é responsável por possuir as autorizações necessárias para utilizar imagens, ilustrações, fontes, marcas, fotografias e demais conteúdos inseridos em seus projetos.

A utilização da aplicação não concede direitos sobre conteúdos protegidos pertencentes a terceiros.

### 7. Gratuidade e comercialização

O Gabarito Bottons de Coração é uma aplicação gratuita, desenvolvida pela Nerdverso e disponibilizada para a comunidade.

É permitida sua utilização para fins pessoais e comerciais na produção de bottons personalizados.

Não é permitida a comercialização da aplicação, a cobrança pelo seu acesso, sua revenda ou distribuição comercial sem autorização da Nerdverso, bem como a remoção dos créditos de autoria ou a apresentação do projeto como sendo de autoria própria.

Uma licença específica de uso, modificação e distribuição poderá ser definida posteriormente.

### 8. Atualizações e continuidade

A Nerdverso poderá modificar, corrigir, atualizar, adicionar ou remover funcionalidades da aplicação, assim como revisar estes termos ou interromper a disponibilização do projeto.

### 9. Ciência dos termos

Ao utilizar a aplicação, o usuário declara estar ciente de sua finalidade, das limitações da versão beta e da necessidade de conferir os resultados antes de iniciar a produção física dos materiais.

Nenhuma disposição destes termos deverá ser interpretada como renúncia a direitos assegurados pela legislação aplicável.

**Desenvolvido por Nerdverso.**

Aplicação gratuita, desenvolvida e voltada para a comunidade.

## Últimas atualizações

### Beta 0.13.10 — Padrões e revisão geral

- Cada camada de padrão memoriza as cores, o fundo, o tamanho e o ângulo de cada estampa visitada. Ao retornar à estampa, seus ajustes são recuperados.
- As configurações permanecem no arquivo `.btz`, no histórico de edição e em camadas duplicadas, que podem ser ajustadas independentemente.
- Revisão das ferramentas de arte, camadas, ajustes, cor, texto, padrões, degradê, elementos, molduras, corte e borracha, além de importação, salvamento e exportação de folhas A4.

### Beta 0.13.9 — Fontes e correções de edição

- Aviso com os nomes das fontes ausentes ao abrir arquivos, recuperação individual e atualização da prévia e das miniaturas após carregar a fonte original.
- Correção do histórico de texto e dos atalhos de setas nos controles de efeitos e de cor.
- A ferramenta **Texto** oferece acesso à edição do degradê ativo e a paleta de cores do design considera os preenchimentos em uso.
- Bloqueio do envio de composições sem conteúdo visível e melhoria da análise de cobertura da sangria e da área de corte.

As melhorias das versões 0.13.7 e 0.13.8 também estão incorporadas. O histórico da impressão acompanha as edições das peças importadas, folhas totalmente vazias são removidas, a preparação da saída protege o lote contra mudanças simultâneas e a colagem ou o arraste de imagens na folha não substitui a composição em edição.

Os testes automatizados foram realizados em Chromium no Linux, com arquivos de teste e cópias de composições reais. Foram verificadas a reabertura dos arquivos, a edição em camadas e a saída A4 a 600 e 800 dpi. A validação em outros navegadores, em computadores modestos e na produção física continua pendente. No editor de degradê, preencha o campo de opacidade com o valor desejado antes de sair, pois deixá-lo vazio pode aplicar 0%.

