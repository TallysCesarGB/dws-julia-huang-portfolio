# Bentolio — Portfolio Page (HTML & CSS)

Projeto desenvolvido como atividade avaliativa da disciplina **Desenvolvimento de Sistemas Web**, do curso técnico/superior em **Análise e Desenvolvimento de Sistemas** do **IFRN — Campus Pau dos Ferros**.

O objetivo da atividade é a **revisão de HTML e CSS**, com foco em marcação semântica, boas práticas de estruturação de código e organização de projeto front-end.

## 📚 Informações acadêmicas

| Campo                | Detalhe                                                                 |
|----------------------|-------------------------------------------------------------------------|
| Instituição          | Instituto Federal do Rio Grande do Norte (IFRN) — Campus Pau dos Ferros |
| Curso                | Análise e Desenvolvimento de Sistemas                                   |
| Disciplina           | Desenvolvimento de Sistemas Web                                         |
| Atividade            | Revisão de HTML e CSS                                                   |

## 🎯 Objetivo da atividade

Reproduzir, apenas com **HTML e CSS puro** (sem frameworks ou bibliotecas de estilo), uma página de portfólio a partir de um layout de referência (template *Bentolio*, disponível na comunidade do Figma), aplicando:

- Tags semânticas do HTML5 (`header`, `main`, `nav`, `section`, `article`, `aside`, `figure`);
- Boas práticas de acessibilidade (texto alternativo em imagens, foco visível em links, respeito a `prefers-reduced-motion`);
- CSS Grid para a construção de um layout do tipo *bento grid*;
- Design responsivo (mobile, tablet e desktop);
- Organização de arquivos e convenções de nomenclatura de classes.

## 🖼️ Preview


![Preview da página](assets/page.png)

## 🛠️ Tecnologias utilizadas

- **HTML5** — marcação semântica da página
- **CSS3** — estilização, variáveis CSS (`:root`) e layout com `grid-template-areas`
- **Google Fonts** — famílias `Inter` (texto) e `Playfair Display` (destaque itálico do título)

Nenhum framework, pré-processador ou biblioteca JavaScript foi utilizado — o projeto é 100% HTML e CSS.

## 📁 Estrutura de pastas

```
portfolio-website
├── assets
│   ├── armchair.png     # imagem ilustrativa do card "Musea"
│   ├── face.png         # retrato utilizado no card de destaque
│   └── flower.png       # elemento decorativo do card de introdução
├── index.html            # estrutura semântica da página
├── style.css              # estilos, variáveis de cor e responsividade
└── README.md              # este arquivo
```

## ✅ Conceitos de HTML/CSS aplicados

- **Semântica**: uso correto de `header`, `nav`, `main`, `article`, `section`, `aside` e `figure`, evitando `div`s desnecessárias.
- **CSS Grid**: layout em bento grid definido via `grid-template-areas`, facilitando a leitura e reorganização em telas menores.
- **Variáveis CSS**: cores, raios de borda e espaçamentos centralizados em `:root` para facilitar manutenção.
- **Responsividade**: media queries em `960px` e `640px` reorganizam o grid de 3 colunas para 1 coluna em dispositivos móveis.
- **Acessibilidade**: `alt` descritivo nas imagens de conteúdo, `role="presentation"` no elemento puramente decorativo, `:focus-visible` nos links e `prefers-reduced-motion` respeitado nas transições.

## ▶️ Como executar o projeto

Por ser um projeto estático (HTML + CSS), não é necessário nenhum servidor ou instalação de dependências:

1. Clone o repositório:
   ```bash
   git clone https://github.com/[seu-usuario]/dws-julia-huang-portfolio.git
   cd portfolio-website
   ```
2. Abra o arquivo `index.html` diretamente no navegador, **ou** utilize a extensão *Live Server* do VS Code para visualizar com recarregamento automático.

## 🔗 Referência de design

Layout baseado no template gratuito **Bentolio — Portfolio Design Template**, disponível na comunidade do Figma:
[figma.com/design/8fExRahXvW3RiXYvZiTrXZ](https://www.figma.com/design/8fExRahXvW3RiXYvZiTrXZ/Bentolio-%7C-Portfolio-Design-Template--Community-)

As imagens em `assets/` (retrato, ambiente com poltrona e ornamento floral) são *placeholders* gerados para fins de demonstração e podem ser substituídas por imagens próprias, mantendo os mesmos nomes de arquivo.

## 👨🏻‍💻 Autor

Tallys Cesar Gurgel Batista — Curso de Análise e Desenvolvimento de Sistemas, IFRN Campus Pau dos Ferros.