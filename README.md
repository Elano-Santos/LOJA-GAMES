# Loja de Games - Angular

Aplicação desenvolvida durante meus estudos de Angular no SENAI.

O projeto simula uma loja de games com sistema de login e área restrita para gerenciamento de produtos.

## Screenshots

### Tela de Login
![Tela de Login](./screenshots/login.png)

### Lista de Produtos
![Lista de Produtos](./screenshots/lista-produto.png)

### Cadastro de Produtos
![Área Restrita](./screenshots/cadastro-produto.png)

## Funcionalidades

- Listagem de produtos na página inicial
- Listagem de produtos na área restrita
- Cadastro de produtos
- Edição de produtos
- Exclusão de produtos
- Sistema de login
- Proteção de rotas com Guards

## Tecnologias utilizadas

- Angular
- TypeScript
- HTML
- CSS
- JSON Server
- Postman

## Conceitos aplicados

- Consumo de API REST
- Requisições HTTP (GET, POST, PUT, DELETE)
- Estrutura de Services
- Controle de acesso com Guards
- Organização de componentes

## Como executar o projeto

### 1. Instalar dependências

```bash
npm install
```

### 2. Iniciar o JSON Server

```bash
json-server --watch db.json
```

### 3. Rodar a aplicação

```bash
ng serve
```

### 4. Acessar no navegador

```
http://localhost:4200
```
## Página de login (acesso)
usuário
````
aluno
````
senha
````
1234
````

## Melhorias futuras

- Melhorar validação dos formulários
- Implementar autenticação com API real
- Melhorar layout responsivo

