# frontend-acessivel-ongs
Projeto educacional que aplica GitFlow, WCAG 2.1 e práticas de deploy em produção para o desenvolvimento de uma SPA acessível e otimizada.
# 🌐 Plataforma Digital para ONGs

Desenvolvimento de uma **plataforma web completa e acessível**, criada com **HTML5**, **CSS3** e **JavaScript**, para oferecer presença digital profissional a **organizações não governamentais (ONGs)**.  
O projeto adota práticas modernas de **versionamento com Git/GitHub**, conformidade com as diretrizes **WCAG 2.1** e otimização para **ambientes de produção**.

---

## 🧩 Sumário
- [Visão Geral](#visão-geral)
- [Objetivos do Projeto](#objetivos-do-projeto)
- [Principais Tecnologias](#principais-tecnologias)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Acessibilidade (WCAG 2.1 AA)](#acessibilidade-wcag-21-aa)
- [Padrões de Versionamento](#padrões-de-versionamento)
- [Guia de Instalação e Execução](#guia-de-instalação-e-execução)
- [Deploy em Produção](#deploy-em-produção)
- [Boas Práticas e Otimização](#boas-práticas-e-otimização)
- [Contribuição](#contribuição)
- [Autor](#autor)
- [Licença](#licença)

---

## 🧭 Visão Geral

A **Plataforma Digital para ONGs** foi desenvolvida como parte de um projeto acadêmico com foco em acessibilidade, versionamento e deploy profissional.  
Seu objetivo é fornecer uma solução digital eficiente e inclusiva para ONGs, permitindo que gerenciem informações institucionais, divulguem projetos e ampliem sua visibilidade online.

---

## 🎯 Objetivos do Projeto

- Consolidar práticas profissionais de desenvolvimento front-end;  
- Aplicar **versionamento estruturado** com Git/GitHub e **estratégia GitFlow**;  
- Garantir **acessibilidade digital** conforme as diretrizes WCAG 2.1 Nível AA;  
- Otimizar o código para **produção e desempenho**;  
- Produzir **documentação técnica** e um **README profissional** completo.

---

## ⚙️ Principais Tecnologias

| Tecnologia | Descrição |
|-------------|------------|
| **HTML5** | Estrutura semântica e acessível das páginas. |
| **CSS3** | Estilização responsiva e design system personalizado. |
| **JavaScript (ES6+)** | Lógica de interação e manipulação dinâmica do DOM. |
| **Git / GitHub** | Controle de versão, GitFlow e versionamento semântico. |
| **WCAG 2.1 AA** | Padrões internacionais de acessibilidade. |

---

## 🧱 Estrutura do Projeto

/
├── index.html
├── /assets
│ ├── /images
│ ├── /css
│ └── /js
├── /docs
│ └── documentação_tecnica.pdf
└── README.md

markdown
Copiar código

---

## ♿ Acessibilidade (WCAG 2.1 AA)

Implementações aplicadas:
- Navegação completa por teclado (tabindex e skip links);  
- Estrutura semântica utilizando `<header>`, `<main>`, `<section>`, `<nav>` e `<footer>`;  
- Contraste mínimo de **4.5:1** entre texto e plano de fundo;  
- Compatibilidade com leitores de tela (atributos ARIA);  
- Versão de **alto contraste** e **modo escuro** acessível.

---

## 🌳 Padrões de Versionamento

**Estratégia GitFlow:**
- `main` → versão de produção;  
- `develop` → versão de desenvolvimento;  
- `feature/*` → novas funcionalidades;  
- `release/*` → preparação de versões;  
- `hotfix/*` → correções emergenciais em produção.

**Commits Semânticos:**
feat: adiciona nova funcionalidade
fix: corrige erro na interface
docs: atualiza documentação
style: ajusta formatação do código
refactor: melhora estrutura sem alterar comportamento
perf: otimiza desempenho

yaml
Copiar código

**Versionamento Semântico:**  
`v1.0.0` — primeira versão estável da aplicação.

---

## 🧠 Guia de Instalação e Execução

### 🔧 Pré-requisitos
- Navegador atualizado (Chrome, Edge, Firefox, Safari);  
- Git instalado ([https://git-scm.com](https://git-scm.com)).

### 💻 O Repositório
```bash https://github.com/Riianjunior/frontend-acessivel-ongs/edit/main/README.md

cd plataforma-digital-ongs
▶️ Executando o Projeto
Abra o arquivo index.html no navegador ou utilize uma extensão de servidor local, como o Live Server do Visual Studio Code.

🚀 Deploy em Produção
O projeto pode ser hospedado em serviços gratuitos como:

GitHub Pages

Vercel

Netlify

Antes do deploy:

Minifique arquivos CSS, JS e HTML;

Comprima imagens (JPEG/PNG/WebP);

Valide a acessibilidade com Lighthouse.

🧠 Boas Práticas e Otimização
Código modular, limpo e reutilizável;

Estrutura semântica e nomes de classes consistentes;

Layout responsivo com abordagem mobile-first;

Redução de dependências externas;

Histórico de commits claro e documentado.

🤝 Contribuição
Faça um fork do projeto;

Crie uma branch (git checkout -b feature/nome-da-feature);

Realize suas alterações e commit (git commit -m "feat: descrição da feature");

Envie (git push origin feature/nome-da-feature);

Abra um Pull Request.

👤 Autor
Rian Junior Hannet Guimarães
Desenvolvedor Front-End
📧 Contato profissional mediante solicitação

