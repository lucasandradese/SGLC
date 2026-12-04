# SGLC

<p align="center">
  <img src="docs/assets/logo-sglc.png" alt="SGLC Logo" width="140" />
</p>

<h3 align="center">
  Sistema de Gestão de Licitações e Compras
</h3>

<p align="center">
  Plataforma web para gestão de processos administrativos, compras, licitações, contratos e aditivos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-MVP%20em%20desenvolvimento-orange" alt="Status do projeto" />
  <img src="https://img.shields.io/badge/Backend-Java%2021%20%7C%20Spring%20Boot%203-red" alt="Backend" />
  <img src="https://img.shields.io/badge/Frontend-Angular-DD0031" alt="Frontend" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1" alt="Database" />
  <img src="https://img.shields.io/badge/Infrastructure-Docker-2496ED" alt="Docker" />
</p>

---

## Sobre o projeto

O **SGLC** é uma plataforma web desenvolvida para centralizar e padronizar o gerenciamento de processos de compras e licitações.

A solução busca proporcionar maior controle operacional, rastreabilidade das movimentações e visibilidade gerencial, integrando as principais etapas do ciclo de vida dos processos administrativos.

### Objetivos

- Centralizar o gerenciamento dos processos;
- Padronizar os fluxos operacionais;
- Garantir rastreabilidade e auditoria;
- Organizar a gestão documental;
- Melhorar a distribuição e o acompanhamento das atividades;
- Disponibilizar indicadores para apoio à tomada de decisão;
- Preparar a arquitetura para operação multiempresa.

---

## Funcionalidades

### Gestão de processos

- Cadastro e acompanhamento de processos;
- Controle por modalidade e prioridade;
- Gestão de responsáveis;
- Controle de etapas e workflow;
- Acompanhamento do ciclo de vida do processo.

### Gestão documental

- Upload e download de documentos;
- Associação de arquivos aos processos;
- Histórico de anexações;
- Organização documental por processo.

### Histórico e auditoria

- Registro automático de eventos;
- Auditoria das ações executadas;
- Histórico de movimentações;
- Linha do tempo do processo.

### Sistema de notificações

**Notificações internas**
- Processo atribuído;
- Processo redistribuído;
- Alteração de etapa;
- Processo concluído.

**Notificações externas**
- Envio de e-mails;
- Histórico de comunicações;
- Controle de tentativas de envio.

### Dashboard gerencial

- Processos em andamento e concluídos;
- Processos por modalidade;
- Processos por etapa;
- Processos por setor;
- Processos por prioridade;
- Fila de trabalho individual.

---

## Arquitetura e tecnologias

O projeto utiliza uma arquitetura baseada em aplicações web, com backend responsável pelas regras de negócio e frontend dedicado à experiência do usuário.

### Backend

| Tecnologia | Finalidade |
|---|---|
| Java 21 | Linguagem de programação |
| Spring Boot 3 | Framework backend |
| Spring Security | Segurança e autorização |
| JWT | Autenticação |
| Spring Data JPA | Persistência de dados |
| PostgreSQL | Banco de dados relacional |
| Flyway | Versionamento do banco |
| OpenAPI / Swagger | Documentação da API |
| Docker | Containerização |

### Frontend

| Tecnologia | Finalidade |
|---|---|
| Angular | Framework frontend |
| TypeScript | Linguagem de programação |
| Angular Material | Componentes de interface |
| Signals | Gerenciamento reativo de estado |
| Reactive Forms | Formulários |
| Chart.js | Visualização de indicadores |

### Infraestrutura

| Tecnologia | Finalidade |
|---|---|
| Ubuntu Server | Sistema operacional |
| Docker | Containerização |
| Docker Compose | Orquestração de containers |
| PostgreSQL | Persistência de dados |
| Nginx | Proxy reverso |

---

## Estrutura do projeto

```text
sglc/
├── backend/        # API e regras de negócio
├── frontend/       # Aplicação web Angular
├── infra/          # Configurações de infraestrutura
├── docs/           # Documentação técnica
└── README.md
```

---

## Módulos do sistema

| Módulo | Responsabilidade |
|---|---|
| Empresa | Gerenciamento das empresas cadastradas |
| Setor | Organização dos setores por empresa |
| Usuário | Autenticação e gerenciamento de usuários |
| Roles | Controle de acesso baseado em papéis |
| Processo | Gestão central dos processos administrativos |
| Etapa | Controle das etapas do workflow |
| Histórico | Registro das movimentações e eventos |
| Documento | Gestão dos arquivos vinculados |
| Notificação Interna | Comunicação dentro da plataforma |
| Notificação Externa | Registro e controle de comunicações externas |

### Perfis iniciais de acesso

- `ADMIN`
- `GESTOR`
- `EXECUTOR`
- `SOLICITANTE`
- `CONSULTA`

---

## Roadmap

### MVP 1.0 — Núcleo operacional

- [ ] Autenticação JWT
- [ ] Gestão de empresas
- [ ] Gestão de setores
- [ ] Gestão de usuários
- [ ] Gestão de perfis e permissões
- [ ] Gestão de etapas
- [ ] Gestão de processos
- [ ] Histórico automático
- [ ] Gestão documental
- [ ] Notificações internas
- [ ] Dashboard inicial

### Versão 1.1 — Evolução gerencial

- [ ] Notificações por e-mail
- [ ] Controle de SLA dos processos
- [ ] Indicadores avançados
- [ ] Relatórios gerenciais

### Versão 2.0 — Expansão funcional

- [ ] Workflow configurável
- [ ] Assinatura eletrônica
- [ ] Integrações externas
- [ ] Aplicação mobile

---

## Status do projeto

<p>
  <img src="https://img.shields.io/badge/Projeto-MVP%20em%20desenvolvimento-orange" alt="MVP em desenvolvimento" />
</p>

O SGLC encontra-se em fase de desenvolvimento, com foco na implementação da infraestrutura, autenticação e construção dos módulos centrais da aplicação.

---

## Licença

**Todos os direitos reservados.**

Este projeto é disponibilizado publicamente para fins de estudo, demonstração e avaliação técnica.

Não é permitida a utilização comercial, redistribuição, modificação ou exploração econômica do código-fonte sem autorização prévia e expressa do autor.

Consulte o arquivo [`LICENSE`](LICENSE) para obter informações completas sobre os termos de uso.

---

## Autor

**Lucas Andrade e Silva**

Desenvolvedor fullstack e idealizador do projeto SGLC.


