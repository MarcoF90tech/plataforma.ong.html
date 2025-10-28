🌐 Plataforma Web "Semente do Futuro" - Gestão e Captação de Recursos

🌟 Visão Geral do Projeto

A Plataforma Web "Semente do Futuro" é um sistema profissional e completo projetado para ONGs, visando profissionalizar sua presença digital, otimizar a gestão de projetos, e maximizar o engajamento de voluntários e a captação de recursos.

O desenvolvimento deste projeto aplicou, de forma integrada, conceitos de HTML5 semântico, CSS3 avançado (via Design System com Tailwind CSS) e JavaScript interativo, simulando um ambiente de desenvolvimento ágil e aderente a padrões de acessibilidade.

🛠️ Tecnologias e Conceitos Aplicados

Este projeto foi construído utilizando os seguintes pilares, conforme as unidades da disciplina:

Pilar Técnico

Tecnologia/Conceito Aplicado

Descrição

HTML5

Estrutura Semântica Complexa

Uso de tags como <main>, <section>, <article>, <aside>, <figure>, <address> e hierarquia de títulos lógica (H1, H2, H3).

CSS3

Tailwind CSS e Mobile-First

Implementação de um Design System com variáveis CSS (cores/fontes), layouts totalmente responsivos e breakpoints bem definidos.

JavaScript

Interatividade e Máscaras

Implementação de troca de visualização (simulando 3 páginas), lógica de barra de progresso e funções de máscara para campos de formulário (CPF, Telefone, CEP).

Ecossistema Web

Acessibilidade e Validação

Conformidade com WCAG (via atributos role, aria-label), validação nativa de formulários (atributos required, pattern) e otimização simulada (uso de loading="lazy").

🚀 Funcionalidades Principais (Mapping com Personas)

O sistema simula três visualizações principais, cada uma atendendo a diferentes perfis de usuário:

1. Página Inicial (Início)

Público: Visitante, Doador/Apoiador.

Conteúdo: Área institucional completa, incluindo Missão, Visão, Valores, Histórico, Conquistas e uma Galeria de Atividades (<figure>).

Contato: Uso da tag <address> para informações de contato, facilitando a interação do Visitante.

2. Projetos Sociais (Projetos)

Público: Voluntário, Doador/Apoiador.

Conteúdo: Lista de projetos detalhados (usando <article>) com indicadores de impacto (simulados).

Captação de Recursos: Seção destacada com barra de progresso (role="progressbar") e metas de arrecadação em tempo real (simuladas por JS).

Engajamento: Chamada clara para o Voluntariado (<aside>).

3. Cadastro de Voluntário (Cadastro)

Público: Voluntário.

Conteúdo: Formulário Complexo e Interativo para inscrição de voluntários.

Agrupamento Lógico: Uso da tag <fieldset> e <legend> para separar Dados Pessoais e Endereço.

Validação e Máscaras:

Validação nativa de HTML5 (ex: required, max para idade, pattern para CPF e Telefone).

JavaScript Dinâmico: Aplicação de máscaras em tempo real para CPF (999.999.999-99), Telefone ((99) 99999-9999) e CEP (99999-999).

📂 Estrutura e Execução do Código

Estrutura de Arquivos

O projeto é entregue em um único arquivo HTML para fins de portabilidade e compilação em ambientes restritos, simulando a estrutura de um projeto profissional:

/plataforma-ong
├── plataforma_ong.html   <-- O arquivo principal que contém todas as páginas (views), estilos e scripts.
└── README.md             <-- Esta documentação.


Como Executar

Download: Baixe o arquivo plataforma_ong.html.

Execução: Abra o arquivo em qualquer navegador web moderno (Chrome, Firefox, Edge, Safari).

Interação: O JavaScript será executado automaticamente no carregamento, aplicando as máscaras de input e exibindo a página inicial (home-view). Utilize o menu de navegação para alternar entre as visualizações simuladas (Início, Projetos, Voluntariado).

📝 Documentação Técnica (Simulação)

Versionamento e Metodologia

O código é mantido em um único arquivo para simplificar, mas o desenvolvimento seguiu a simulação da Metodologia Ágil (Scrum/Kanban), com foco em:

Definição de Personas (Admin, Voluntário, Doador, Visitante).

Design Mobile-First.

Testes de validação nativa e interação JS.

Otimização e SEO

SEO: Uso de tags <title> e estrutura semântica para indexação de conteúdo.

Desempenho: Uso de CDN para CSS (Tailwind), otimização simulada de imagens via placeholders URL e o atributo loading="lazy".

Autor: Marco Aurélio Fernandes Figueira

Data: Outubro/2025

Repositório: https://github.com/MarcoF90tech/plataforma.ong.html
