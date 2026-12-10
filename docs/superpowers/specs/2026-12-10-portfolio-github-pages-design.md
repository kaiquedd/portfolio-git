# Especificação de design — Portfólio GitHub Pages

**Status:** design aprovado; aguarda revisão desta especificação antes da implementação.  
**Repositório:** `kaiquedd/portfolio-git`  
**Data:** 2026-12-10

## Objetivo

Criar um portfólio pessoal de uma página, publicado pelo GitHub Pages, para cumprir a Atividade 7. A página deve identificar Kaique Araújo Xavier, apresentar sua formação e interesses, exibir contatos autorizados e destacar três projetos.

## Contexto e conteúdo

- Estudante do quarto período de Sistemas de Informação na Universidade Federal de Ciência e Inovação (UFCI), campus Varginha.
- Interesse principal em programação back-end, microserviços e SaaS; considera análise de dados uma área interessante.
- Objetivo profissional: tornar-se engenheiro de software e trabalhar no exterior.
- Contatos: perfil público do GitHub e e-mail fornecido pelo usuário para publicação.
- Projetos selecionados:
  - [LabProg2 Agritech Analysis](https://github.com/kaiquedd/labprog2-agritech-analysis): pesquisa sobre investimento em P&D e inovação no agronegócio, com dados PINTEC.
  - [Análise de Dados](https://github.com/kaiquedd/Analise-de-Dados): análise de sinistros em rodovias federais com dados PRF e IBGE.
  - [Project FAPEMING](https://github.com/kaiquedd/Project-FAPEMING): projeto educacional de programação, aplicações e inteligência artificial.

A redação da bio deve preservar esses fatos e apresentar a análise de dados como interesse secundário, sem atribuir experiência profissional não informada.

## Direção visual aprovada

Página clara e legível, com azul profundo, azul acinzentado e verde-petróleo como acento. O conteúdo será alinhado à esquerda e organizado como uma apresentação editorial: identificação e foco profissional primeiro, bio em seguida, projetos em linhas compactas e contato ao final. Em telas estreitas, as seções passam para uma coluna. Evitar cartões repetidos, animações decorativas e linguagem de terminal como tema dominante.

## Estrutura e implementação

- Arquivos na raiz: `index.html` e `style.css`.
- HTML semântico em português (`lang="pt-BR"`); CSS separado, sem framework, JavaScript ou dependências externas.
- O HTML terá as seções Sobre, Projetos e Contato, com links diretos aos três repositórios escolhidos.
- Layout responsivo, contraste legível, foco visível por teclado e respeito à preferência de movimento reduzido.
- Publicação do GitHub Pages pela branch `main`, diretório raiz, no endereço esperado `https://kaiquedd.github.io/portfolio-git/`.

## Etapas e commits

1. Adicionar o conteúdo do `index.html` e publicá-lo pela configuração do GitHub Pages.
2. Validar o link público e a presença do conteúdo.
3. Adicionar `style.css` em commit separado e confirmar a atualização automática do site.

## Critérios de aceite

- Repositório público `kaiquedd/portfolio-git`.
- `index.html` na raiz e link de CSS válido após a etapa de estilo.
- Nome, formação, bio, contatos autorizados e três links de projeto corretos.
- GitHub Pages ativo e site acessível pelo navegador, com conteúdo atualizado após o commit de CSS.
