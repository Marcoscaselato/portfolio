# Portfólio Pessoal — Marcos Antonio Caselato

Repositório do portfólio web desenvolvido em **HTML5, CSS3 e JavaScript** para reunir, organizar e apresentar os projetos e atividades produzidos no curso **Técnico em Informática para a Internet (Turma Ômega — SESI / SENAI)**, em Varginha/MG.

O site foi construído em arquivo único (`index.html`), com foco em clareza visual, identidade própria inspirada na área de tecnologia e jogos, navegação fluida entre seções e integração direta com os repositórios públicos do GitHub.

---

## Sumário

1. [Acesso ao Site](#acesso-ao-site)
2. [Estrutura Geral da Página](#estrutura-geral-da-página)
3. [Detalhamento das Seções e dos 5 Cards](#detalhamento-das-seções-e-dos-5-cards)
   - [Cabeçalho e Navegação](#cabeçalho-e-navegação)
   - [Apresentação e Sobre Mim](#apresentação-e-sobre-mim)
   - [Card 1 — Capa do Meu Álbum](#card-1--capa-do-meu-álbum)
   - [Card 2 — Dashboard: Quem Eu Sou](#card-2--dashboard-quem-eu-sou)
   - [Card 3 — Lógica de Programação (Mundo SENAI 2026)](#card-3--lógica-de-programação-mundo-senai-2026)
   - [Card 4 — Janela de Johari](#card-4--janela-de-johari)
   - [Card 5 — Árvore das Profissões](#card-5--árvore-das-profissões)
4. [Identidade Visual e Design](#identidade-visual-e-design)
5. [Recursos Técnicos e Interatividade](#recursos-técnicos-e-interatividade)
6. [Integração de Imagens e Links Externos](#integração-de-imagens-e-links-externos)
7. [Estrutura de Arquivos](#estrutura-de-arquivos)
8. [Como Executar Localmente](#como-executar-localmente)
9. [Autor](#autor)

---

## Acesso ao Site

> **GitHub Pages:** `https://marcoscaselato.github.io/portfolio/`  
> *(Caso o nome deste repositório seja diferente de `portfolio`, substitua o final do link pelo nome exato do repositório.)*

---

## Estrutura Geral da Página

A página segue um fluxo vertical contínuo, com blocos empilhados um abaixo do outro para facilitar a leitura tanto em computadores quanto em celulares:

1. **Plano de fundo animado:** camada fixa atrás do conteúdo com controles de videogame caindo em efeito cachoeira.
2. **Barra de navegação superior (`<header>`):** fixa no topo da tela para acesso rápido a qualquer seção.
3. **Abertura e "Sobre mim" (`<section class="intro">`):** apresentação pessoal e 4 tópicos de resumo.
4. **Lista de 5 cards principais (`.lista-secoes`):** cada atividade e projeto em seu próprio card com cabeçalho, etiqueta de categoria, conteúdo detalhado e botões de acesso.
5. **Rodapé (`<footer>`):** assinatura e link direto para o perfil no GitHub.

---

## Detalhamento das Seções e dos 5 Cards

### Cabeçalho e Navegação

- Exibe o nome **Marcos Caselato** à esquerda e o menu de âncoras à direita:
  - `Sobre Mim` (`#sobre-mim`)
  - `1. Álbum` (`#album`)
  - `2. Dashboard` (`#dashboard`)
  - `3. Mundo SENAI` (`#mundo-senai`)
  - `4. Johari` (`#johari`)
  - `5. Árvore` (`#arvore`)
- Utiliza `position: sticky`, fundo semitransparente e desfoque (`backdrop-filter: blur(8px)`), além de rolagem suave (`scroll-behavior: smooth`) ao clicar nos links.

---

### Apresentação e Sobre Mim

Logo abaixo do título **Portfólio de Marcos Antonio Caselato** e da identificação do curso (**Técnico em Informática para Internet • SESI / SENAI**), há um cartão de destaque com borda lateral em azul-marinho contendo:

- **Texto pessoal:** conta a rotina ligada a jogos (sozinho ou com amigos conhecidos ao longo da trajetória no SESI), o relacionamento iniciado na escola, a escolha pela Turma Ômega por paixão à computação e o aprendizado com os instrutores.
- **4 tópicos de resumo:**
  - **Formação atual:** Técnico de Informática para a Internet (Turma Ômega — SESI/SENAI).
  - **Paixão pela área:** Programação, lógica, montagem e manutenção de hardware.
  - **No tempo livre:** Jogos no PC, sozinho ou em call com os amigos do SESI.
  - **Meta para o futuro:** Trabalhar com tecnologia e conquistar meu sossego bem de vida.

---

### Card 1 — Capa do Meu Álbum

- **Categoria:** `Identidade & Expressão`
- **Objetivo:** representar quem sou hoje por meio de uma capa de álbum musical e sua lista de faixas.
- **Conteúdo exibido no card:**
  - **Imagem da capa** carregada diretamente do repositório [`capa-do-album`](https://github.com/Marcoscaselato/capa-do-album).
  - **Os 6 elementos obrigatórios da capa**, organizados em grade de 2 colunas:
    1. **Título do álbum:** *Entre o Jogo e a Realidade*
    2. **Nome artístico:** *Marcos Caselato*
    3. **Imagem central:** *Notebook com código e lógica*
    4. **Paleta de 3 cores:** *Azul-marinho, Branco e Laranja âmbar*
    5. **Fundo:** *Ambiente de programação e tecnologia*
    6. **Selo (inegociável):** *Minha paz*
  - **As 5 faixas do álbum**, exibidas em uma área inferior dedicada com numeração, tipo e significado:
    - **Faixa 01 — Uma crença:** Deus — aquilo em que eu acredito mesmo sem precisar de prova.
    - **Faixa 02 — Um valor:** Reciprocidade — trato as pessoas exatamente da forma como elas me tratam.
    - **Faixa 03 — Um talento:** Jogar jogos e aprender coisas novas rápido, com facilidade na prática.
    - **Faixa 04 — Um medo:** Sentir-se sozinho.
    - **Faixa 05 — Um sonho:** Ter o meu sossego e estar bem de vida.
- **Botão de ação:** acesso direto ao [repositório `capa-do-album`](https://github.com/Marcoscaselato/capa-do-album).

---

### Card 2 — Dashboard: Quem Eu Sou

- **Categoria:** `Dashboard Pessoal`
- **Objetivo:** apresentar dados pessoais, números marcantes e interesses em formato de painel visual.
- **Conteúdo exibido no card:**
  - **Cabeçalho do painel:** título *"Quem sou eu"*, identificação de Marcos Caselato (`kiraitsgod`), cidade (Varginha, MG) e identificação da turma (*SESI • Técnico de Informática para a Internet • Turma Ômega*).
  - **4 blocos de métricas em destaque:**
    | Dado | Descrição |
    | :--- | :--- |
    | **15** | anos de idade |
    | **1 ano** | de namoro |
    | **12 anos** | estudando no SESI |
    | **5** | franquias favoritas de jogos |
  - **Painel "Perfil":** ficha estruturada com Nome (*Marcos Caselato*), Nick (*kiraitsgod*), Cidade (*Varginha, Minas Gerais*), Curso (*Técnico de Informática para a Internet*) e Turma (*Ômega, no SESI*).
  - **Painel "Do que eu gosto":** etiquetas visuais destacando *God of War*, *Need for Speed*, *Mortal Kombat*, *GTA San Andreas*, *GTA V*, *Programação* e *Hardware*, acompanhadas de uma breve descrição da rotina no PC.

---

### Card 3 — Lógica de Programação (Mundo SENAI 2026)

- **Categoria:** `Projeto em Equipe`
- **Objetivo:** apresentar o projeto interativo criado para o evento **Mundo SENAI 2026**, desenvolvido em equipe por **Gabriel, Gustavo, Henzo, Marcos, Pedro e Rafael**, sob orientação do instrutor **Iago Teixeira**.
- **Proposta do projeto:** traduzir fundamentos de Lógica de Programação para uma experiência visual usando a analogia de uma receita de bolo (*Chef Lógico*).
- **Conteúdo exibido no card:**
  - **Captura de tela** do projeto carregada do repositório [`Mundo-senai-2026`](https://github.com/Marcoscaselato/Mundo-senai-2026).
  - **Tópicos abordados na apresentação:**
    - **Algoritmos e Fluxograma:** geração passo a passo com tomada de decisão.
    - **Variáveis e Tipos de Dados:** quiz prático com Texto, Número e Lógico.
    - **Estruturas de Controle:** simulador de notas (`SE / SENÃO`) e loop de vidas (`ENQUANTO`) com engrenagens animadas.
    - **Lógica Universal:** comparação da mesma regra em Python, JavaScript e Java.
- **Botões de ação:**
  - [Abrir Apresentação (GitHub Pages)](https://marcoscaselato.github.io/Mundo-senai-2026/)
  - [Ver Repositório no GitHub](https://github.com/Marcoscaselato/Mundo-senai-2026)
  - [Abrir App no Render](https://cheflogico.onrender.com)

---

### Card 4 — Janela de Johari

- **Categoria:** `Autoconhecimento`
- **Objetivo:** registrar o mapeamento dos quatro quadrantes da **Janela de Johari** (modelo criado por Joseph Luft e Harrington Ingham), realizado em 12/11, comparando autopercepção e feedback de colegas e pessoas próximas.
- **Conteúdo exibido no card:**
  - **Imagem da tabela** carregada diretamente do repositório [`Janela-de-Johari`](https://github.com/Marcoscaselato/Janela-de-Johari).
  - **Resumo dos 4 quadrantes:**
    - **Aberto:** alegre, amigável, autêntico, cooperativo, comprometido, responsável, educado, respeitoso, calmo e curioso.
    - **Ponto Cego:** disciplinado, inteligente e decidido.
    - **Oculto:** reservado, cauteloso, persistente, prático, verdadeiro e trabalhador.
    - **Desconhecido:** observador.
- **Botão de ação:** acesso direto ao [repositório `Janela-de-Johari`](https://github.com/Marcoscaselato/Janela-de-Johari).

---

### Card 5 — Árvore das Profissões

- **Categoria:** `Mundo do Trabalho`
- **Objetivo:** apresentar a pesquisa genealógica das profissões da família, conectando a trajetória das gerações anteriores ao caminho escolhido na área de tecnologia.
- **Conteúdo exibido no card:**
  - **Imagem da árvore** carregada diretamente do repositório [`arvore-genealogica`](https://github.com/Marcoscaselato/arvore-genealogica).
  - **Mapeamento por geração:**
    - **Avós Paternos:** Vô João (Soldador da CBC) e Vó Vilma (Professora de História).
    - **Avós Maternos:** Vô Antônio (Banqueiro) e Vó Lídia (Caixa de mercado).
    - **Pais:** Pai Carlos (Montador de projetos de caldeira) e Mãe Kely (Vendedora de roupa).
    - **Geração Atual:** Marcos (Estudante de Informática para Internet).
- **Botão de ação:** acesso direto ao [repositório `arvore-genealogica`](https://github.com/Marcoscaselato/arvore-genealogica).

---

## Identidade Visual e Design

A estética do portfólio foi alinhada às cores da capa do álbum (*azul-marinho, branco e laranja âmbar*), equilibrando leitura confortável e identidade própria:

| Elemento | Cor / Valor | Uso na interface |
| :--- | :--- | :--- |
| **Fundo principal** | `#e5ebf3` | Azul-acinzentado suave de fundo da página |
| **Cor primária** | `#1e3a5f` / `#162a45` | Títulos, botões principais, etiquetas do dashboard e controles do fundo |
| **Cor de destaque** | `#c96f1d` | Marcadores, numeração das faixas, subtítulos do dashboard, hover do menu e parte dos controles |
| **Superfície dos cards** | `rgba(255, 255, 255, 0.95)` | Cards principais com leve transparência sobre o fundo animado |
| **Subcards internos** | `#f5f8fc` com borda `#dfe7f2` | Métricas, elementos do álbum e painéis do dashboard |

**Tipografia (Google Fonts):**
- **DM Sans:** utilizada em textos corridos, títulos e botões para leitura limpa.
- **JetBrains Mono:** utilizada em etiquetas, subtítulos técnicos, números de faixas e chaves do perfil, trazendo referência direta à área de programação.

---

## Recursos Técnicos e Interatividade

- **Cachoeira de controles no fundo (JavaScript + SVG + CSS):**
  - Um script leve gera dinamicamente **22 ícones vetoriais (SVG)** de controles de videogame dentro da camada fixa `#fundoControles` (`z-index: 0` e `pointer-events: none`, sem atrapalhar cliques ou leitura).
  - Cada controle recebe propriedades sorteadas individualmente: tamanho (`28px` a `54px`), posição horizontal distribuída pela largura da tela, duração da queda (`14s` a `28s`), atraso inicial negativo (para a animação já começar preenchida), opacidade discreta (`0.08` a `0.18`) e cor alternada entre azul-marinho e âmbar.
  - Combina duas animações CSS independentes (`@keyframes cair` na vertical e `@keyframes balancar` com deslocamento lateral e leve rotação), criando um movimento fluido e natural.
- **Acessibilidade de movimento:** inclui a regra `@media (prefers-reduced-motion: reduce)` para pausar as animações caso o sistema operacional do visitante esteja configurado para reduzir movimentos.
- **Microinterações:** elevação suave nos cards ao passar o mouse (`transform: translateY(-3px)`), destaque de borda nas faixas do álbum e feedback visual nos botões.
- **Responsividade (`@media (max-width: 820px)`):** reorganiza automaticamente o cabeçalho, empilha as colunas dos projetos, transforma os 6 elementos do álbum e os 2 painéis do dashboard em coluna única e ajusta as 4 métricas do dashboard para uma grade `2×2` em telas menores.
- **Segurança nos links externos:** todos os links que abrem em nova aba (`target="_blank"`) utilizam `rel="noopener noreferrer"`.

---

## Integração de Imagens e Links Externos

Para manter este repositório leve e sempre sincronizado com os projetos originais, as imagens dos cards são carregadas diretamente via `raw.githubusercontent.com`:

| Card | Arquivo carregado | Repositório de origem |
| :--- | :--- | :--- |
| 1. Capa do Álbum | `capa do album.jpg` | `Marcoscaselato/capa-do-album` |
| 3. Mundo SENAI 2026 | `cheflogico.PNG` | `Marcoscaselato/Mundo-senai-2026` |
| 4. Janela de Johari | `Cópia de Janela de Johari.png` | `Marcoscaselato/Janela-de-Johari` |
| 5. Árvore das Profissões | `arvore.png` | `Marcoscaselato/arvore-genealogica` |

---

## Estrutura de Arquivos

```text
.
├── index.html   # Código completo do portfólio (estrutura HTML, estilos CSS e script JS)
└── README.md    # Documentação detalhada do projeto
```

---

## Como Executar Localmente

Como o projeto não depende de frameworks nem etapas de build, basta seguir estes passos:

1. Clone o repositório ou baixe os arquivos:
   ```bash
   git clone [https://github.com/Marcoscaselato/portfolio.git](https://github.com/Marcoscaselato/portfolio.git)
   ```
   *(Substitua `portfolio` pelo nome exato do repositório, se diferente.)*
2. Abra a pasta do projeto.
3. Dê um duplo clique no arquivo `index.html` para abri-lo diretamente no navegador (ou utilize a extensão **Live Server** no VS Code).

> **Observação:** é necessária conexão com a internet para carregar as fontes do Google Fonts e as imagens hospedadas nos repositórios do GitHub.

---

## Autor

**Marcos Antonio Michalski Caselato**  
Estudante do curso **Técnico em Informática para a Internet** — **SESI / SENAI** (Turma Ômega)  
Varginha, Minas Gerais  
GitHub: [@Marcoscaselato](https://github.com/Marcoscaselato)