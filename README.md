# 📊 Sistema Gestão Empresarial
## Resumo
Sistema web ERP em desenvolvimento como projeto integrador do curso de Análise e Desenvolvimento de Sistemas. O MVP atual oferece cadastro e login de usuários, cadastro e consulta de produtos e indicadores de estoque calculados com dados do SQLite.

### 🎯 Finalidade do Projeto
Este projeto tem como objetivo desenvolver um sistema de gestão empresarial (ERP) capaz de centralizar processos administrativos de pequenos negócios. A proposta de longo prazo inclui pedidos, clientes, pagamentos e relatórios; esses módulos ainda não estão todos implementados. O MVP prioriza autenticação, produtos e acompanhamento básico de estoque.

A proposta é oferecer uma solução prática e acessível para digitalizar operações que muitas vezes ainda são feitas de forma manual ou descentralizada.

---

### 👥 Público-Alvo
O sistema é voltado para:

- 🏬 Pequenas e médias empresas (PMEs)  
- 👨‍💼 Empreendedores e gestores  
- 🧾 Setores administrativos e financeiros  
- 📦 Negócios que precisam gerenciar pedidos e operações  

---

### 🚀 Benefícios esperados
- Reunir informações de produtos e estoque em um único sistema
- Facilitar a consulta de quantidades e itens que precisam de reposição
- Evoluir gradualmente para apoiar outros processos administrativos

---

### 💡 Visão Geral
A plataforma foi pensada para ser intuitiva, eficiente e escalável, podendo ser adaptada para diferentes tipos de negócio. Além disso, busca aplicar boas práticas de desenvolvimento, organização de código e arquitetura de sistemas, servindo também como projeto de aprendizado e portfólio.

## Infraestrutura Técnica

### 🌐 Front-end web

![HTML5](https://img.shields.io/badge/HTML5-E34F26?&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=222)

### ⚙️ Back-end

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)


### 🗄️ Banco de Dados

![SQLite](https://img.shields.io/badge/SQLite-07405E?&logo=sqlite&logoColor=white)

## Fluxo implementado — diagrama de sequência
```mermaid
sequenceDiagram
    actor U as Usuário
    participant W as Navegador
    participant F as Flask
    participant DB as SQLite

    U->>W: Abre a tela de login
    W->>F: GET /login
    F-->>W: Formulário de acesso
    U->>W: Informa e-mail e senha
    W->>F: POST /login com token CSRF
    F->>DB: Busca usuário pelo e-mail
    DB-->>F: Usuário, hash e situação da conta
    F->>F: Confere senha e conta ativa
    alt Credenciais válidas
        F-->>W: Cria sessão e redireciona para /
        W->>F: GET /
        F->>DB: Consulta indicadores e produtos em atenção
        DB-->>F: Dados atuais de produtos e estoque
        F-->>W: Renderiza o dashboard
    else Credenciais inválidas
        F-->>W: Mostra mensagem de erro no login
    end

    U->>W: Envia o formulário de produto
    W->>F: POST /produtos/novo com token CSRF
    F->>F: Valida sessão e campos
    F->>DB: INSERT do produto
    F->>DB: COMMIT
    DB-->>F: Confirma gravação
    F-->>W: Mensagem de sucesso e redirecionamento
    W->>F: GET /pages/produtos/produtos.html
    F->>DB: SELECT dos produtos cadastrados
    DB-->>F: Lista de produtos
    F-->>W: Renderiza a lista e alertas de estoque

    W->>F: GET /health
    F->>DB: SELECT 1
    DB-->>F: Conexão disponível
    F-->>W: JSON com status e banco conectado
```

O módulo de faturamento é uma interface visual e ainda não registra vendas no banco. O diagrama não inclui recursos planejados que ainda não estão implementados.

## Link
[Diagrama de Estado](https://raw.githubusercontent.com/LeonardoMartins08/sistema-gestao-empresarial/refs/heads/main/Engenharia%20de%20Software/diagrama-estado.md)

[Diagrama de sequência (planejamento anterior)](https://raw.githubusercontent.com/LeonardoMartins08/sistema-gestao-empresarial/refs/heads/main/Engenharia%20de%20Software/Diagrama%20de%20Sequ%C3%AAncia.png)

[Diagrama de sequência do MVP — SVG para banner](Engenharia%20de%20Software/Diagrama_Sequencia_Banner_ERP.svg)

[Caso de uso](github.com/LeonardoMartins08/sistema-gestao-empresarial/blob/main/Engenharia%20de%20Software/Caso%20de%20Uso.png?raw=true)

[Figma](https://www.figma.com/make/uHUuGhyVEp9BeUHooPYxQl/Loja-com-estoque-e-faturamento?p=f&t=ASkgMtrTasQzfoQn-0&fullscreen=1)
 - dashboard: Enzo Longo Bardo
 - estoque: Diego Favini Giacomo
 - Faturamento: Mateus de Freitas Martins






## 📌 Integrantes:

- Leonardo Martins
- Enzo Longo Bardo
- Mateus De Freitas Martis
- Diego Favini Giacomo

## Backend Python e banco SQLite

O back-end usa Flask. A biblioteca `sqlite3`, incluída no Python, cria e acessa o banco local `instance/erp.sqlite3`. O arquivo do banco é gerado na máquina e ignorado pelo Git; o esquema fica versionado em `database/schema_sqlite.sql`. Cadastro, login, logout e proteção de sessão são processados pelo Flask.

Para preparar o ambiente no PowerShell, na raiz do projeto:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m flask --app app init-db
.\.venv\Scripts\python.exe -m flask --app app run --debug
```

O comando `init-db` cria as tabelas `usuarios` e `produtos` se ainda não existirem. `http://127.0.0.1:5000/health` informa se o Flask conseguiu consultar o SQLite. Acesse `/cadastro` para criar a primeira conta e `/login` para entrar; depois do login, o Flask abre o painel em `/`.

Na tela **Estoque**, o formulário de produto envia os dados para `POST /produtos/novo`. O Flask valida os campos e grava o produto com uma consulta parametrizada no SQLite. A lista abaixo do formulário consulta os produtos salvos e sinaliza quando a quantidade está no limite mínimo ou abaixo dele. Campos da tela correspondem à tabela `produtos`: nome, descrição, preço, quantidade e estoque mínimo.

No dashboard, os indicadores de produtos, unidades, valor estimado em estoque e necessidade de reposição são calculados a partir da tabela `produtos`. Os painéis de vendas e atividade recente exibem estados vazios até que existam tabelas e funcionalidades para registrar esses dados.

`database/Estrutura.sql` e `database/Usuarios.sql` são scripts da versão anterior com MySQL e não são usados pelo Flask. O esquema ativo é `database/schema_sqlite.sql`; o banco é o arquivo local `instance/erp.sqlite3`.

## Documentação do projeto

- [Rascunho do relatório de atividades de extensão](Engenharia%20de%20Software/Relatorio_Atividades_Extensao_Sistema_Gestao_Empresarial.docx) — contém campos destacados que o grupo deve preencher e validar antes da entrega.

