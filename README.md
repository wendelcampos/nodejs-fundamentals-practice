# 🎫 Suporte Tickets - API de Gerenciamento

> **Projeto criado para praticar os fundamentos do Node.js** 🚀

Este projeto é uma API REST completa para gerenciamento de tickets de suporte técnico, desenvolvida do zero utilizando apenas os módulos nativos do Node.js. O objetivo principal é demonstrar e praticar os conceitos fundamentais da plataforma Node.js sem depender de frameworks externos.

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Como Executar](#como-executar)
- [Endpoints da API](#endpoints-da-api)
- [Conceitos Node.js Aplicados](#conceitos-nodejs-aplicados)
- [Contribuição](#contribuição)
- [Licença](#licença)

## 🎯 Sobre o Projeto

O **Suporte Tickets** é uma aplicação backend que simula um sistema de gerenciamento de tickets de suporte técnico. Foi desenvolvido especificamente para praticar e demonstrar os conceitos fundamentais do Node.js, incluindo:

- **HTTP Server nativo** - Criação de servidor sem frameworks
- **Sistema de rotas customizado** - Implementação manual de roteamento
- **Middlewares** - Processamento de requisições e respostas
- **Manipulação de arquivos** - Sistema de banco de dados baseado em JSON
- **Módulos ES6** - Uso de imports/exports modernos
- **Tratamento de dados** - CRUD completo com validações

## ✨ Funcionalidades

- ✅ **Criar tickets** de suporte com equipamento, descrição e usuário
- ✅ **Listar tickets** com filtros opcionais
- ✅ **Atualizar tickets** existentes
- ✅ **Fechar tickets** (mudança de status)
- ✅ **Remover tickets** do sistema
- ✅ **Persistência de dados** em arquivo JSON
- ✅ **Validação de dados** e tratamento de erros

## 🛠️ Tecnologias Utilizadas

- **Node.js** - Runtime JavaScript
- **Módulos nativos** - `http`, `fs`, `crypto`, `url`
- **ES6 Modules** - Import/Export modernos
- **JSON** - Armazenamento de dados
- **Git** - Controle de versão

## 📁 Estrutura do Projeto

```
suporte-tickets/
├── src/
│   ├── controllers/          # Lógica de negócio
│   │   └── tickets/         # Controllers específicos para tickets
│   │       ├── create.js    # Criação de tickets
│   │       ├── index.js     # Listagem de tickets
│   │       ├── update.js    # Atualização de tickets
│   │       ├── updateStatus.js # Mudança de status
│   │       └── remove.js    # Remoção de tickets
│   ├── database/            # Camada de dados
│   │   ├── database.js      # Classe principal do banco
│   │   └── db.json          # Arquivo de persistência
│   ├── middlewares/         # Processadores de requisição
│   │   ├── jsonHandler.js   # Parser de JSON
│   │   └── routeHandler.js  # Gerenciador de rotas
│   ├── routes/              # Definição de rotas
│   │   ├── index.js         # Rota principal
│   │   └── tickets.js       # Rotas de tickets
│   ├── utils/               # Utilitários
│   │   ├── extractQueryParams.js # Extração de parâmetros
│   │   └── parseRoutePath.js     # Parser de caminhos
│   └── server.js            # Servidor principal
├── package.json             # Configurações do projeto
└── README.md               # Este arquivo
```

## 🚀 Como Executar

### Pré-requisitos

- Node.js 18+ instalado
- Git para clonar o repositório

### Instalação

1. **Clone o repositório**
   ```bash
   git clone <url-do-repositorio>
   cd suporte-tickets
   ```

2. **Instale as dependências** (não há dependências externas)
   ```bash
   # O projeto usa apenas módulos nativos do Node.js
   # Não é necessário npm install
   ```

3. **Execute o projeto**
   ```bash
   # Modo desenvolvimento (com watch)
   npm run dev
   
   # Ou execute diretamente
   node src/server.js
   ```

4. **Acesse a API**
   - Servidor rodando em: `http://localhost:3333`
   - Endpoint de teste: `http://localhost:3333/tickets`

## 🔌 Endpoints da API

### Tickets

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `POST` | `/tickets` | Criar novo ticket |
| `GET` | `/tickets` | Listar todos os tickets |
| `PUT` | `/tickets/:id` | Atualizar ticket existente |
| `PATCH` | `/tickets/:id/close` | Fechar ticket (mudar status) |
| `DELETE` | `/tickets/:id` | Remover ticket |

### Exemplo de Uso

#### Criar Ticket
```bash
curl -X POST http://localhost:3333/tickets \
  -H "Content-Type: application/json" \
  -d '{
    "equipment": "Notebook Dell",
    "description": "Não liga mais",
    "user_name": "João Silva"
  }'
```

#### Listar Tickets
```bash
curl http://localhost:3333/tickets
```

## 🧠 Conceitos Node.js Aplicados

### 1. **HTTP Server Nativo**
- Criação de servidor usando `http.createServer()`
- Manipulação manual de requisições e respostas
- Controle total sobre o ciclo de vida das requisições

### 2. **Sistema de Middlewares**
- Processamento sequencial de requisições
- Separação de responsabilidades
- Reutilização de código

### 3. **Roteamento Customizado**
- Implementação manual de sistema de rotas
- Mapeamento de métodos HTTP para controllers
- Suporte a parâmetros dinâmicos (`:id`)

### 4. **Manipulação de Arquivos**
- Leitura e escrita assíncrona com `fs.promises`
- Persistência de dados em JSON
- Sistema de banco de dados simples mas funcional

### 5. **Módulos ES6**
- Uso de `import/export` statements
- Módulos nativos do Node.js (`node:http`, `node:fs`, `node:crypto`)
- Estrutura modular e organizada

### 6. **Tratamento de Dados**
- CRUD completo (Create, Read, Update, Delete)
- Validação e sanitização de dados
- Filtros e busca implementados

## 🎓 Aprendizados do Projeto

Este projeto demonstra como construir uma API REST completa usando apenas os fundamentos do Node.js:

- ✅ **Compreensão profunda** do funcionamento interno do Node.js
- ✅ **Controle total** sobre requisições HTTP
- ✅ **Arquitetura limpa** sem dependências externas
- ✅ **Performance otimizada** com módulos nativos
- ✅ **Base sólida** para aprender frameworks como Express.js

## 🤝 Contribuição

Este é um projeto educacional, mas contribuições são bem-vindas! Se você quiser:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença ISC. Veja o arquivo `LICENSE` para mais detalhes.

---

*Autor: Wendel Campos Aguiar*
