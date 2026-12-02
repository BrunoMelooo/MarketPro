# 🛒 MarketPro — Sistema de Gestão e E-commerce de Supermercado

Aplicação web desenvolvida em **Angular** para simulação de uma loja virtual de supermercado integrada a um painel administrativo de gestão interna (controle de estoque, preços, faturamento e pedidos).

---

## 🚀 Funcionalidades

### 🛍️ Área do Cliente (Loja Virtual)
* **Catálogo de Produtos:** Listagem dinâmica de itens com filtro por busca e categorias.
* **Carrinho de Compras:** Adição, remoção e ajuste de quantidades em tempo real, com validação automática de disponibilidade em estoque.
* **Finalização de Pedido:** Registro da compra na API, cálculo de total e baixa automática no estoque dos produtos adquiridos.

### 🔐 Área Administrativa (`/gestao-interna`)
* **Acesso Protegido:** Controle de acesso via `Route Guard` (`GuardaAutenticacaoGuard`), exigindo autenticação com perfil de administrador.
* **Dashboard Gerencial:** Visão geral com métricas de faturamento, total de pedidos, itens cadastrados e alertas de estoque baixo.
* **Gerenciamento de Estoque e Preços (`/gestao-interna/estoque`):** Edição rápida (*inline*) de valores (`R$`) e quantidades em estoque diretamente na tabela, além de exclusão de itens.
* **Cadastro de Produtos (`/gestao-interna/adicionar`):** Formulário dedicado para inclusão de novas mercadorias no catálogo.

---

## 🛠️ Tecnologias Utilizadas

* **Frontend:** Angular 15, TypeScript, HTML5, CSS3
* **Gráficos e Métricas:** `ng2-charts` / `chart.js`
* **API Mock (Backend Local):** `json-server`

---

## 📦 Pré-requisitos

Antes de iniciar, certifique-se de ter instalado em sua máquina:
* [Node.js](https://nodejs.org/) (versão LTS recomendada)
* [Angular CLI](https://angular.io/cli) (opcional, pode ser executado via `npm start`)

---

## ⚙️ Como Executar o Projeto

### 1. Clonar o repositório
```bash
git clone https://github.com/BrunoMelooo/MarketPro.git
cd MarketPro
```

### 2. Instalar as dependências
```bash
npm install --legacy-peer-deps
```

### 3. Iniciar a API Mock (`json-server`)
Em um terminal na raiz do projeto (onde fica o arquivo `db.json`), execute:
```bash
npx json-server --watch db.json --port 3000
```
> *Caso utilize uma versão mais recente do `json-server` que não exija a flag `--watch`, execute:* `npx json-server db.json --port 3000`

### 4. Iniciar a aplicação Angular
Em um segundo terminal na mesma pasta, execute:
```bash
npm start
```
Acesse no navegador: **`http://localhost:4200`**

---

## 📁 Estrutura Principal do Projeto

```text
src/
├── app/
│   ├── guards/          # Proteção de rotas administrativas
│   ├── models/          # Interfaces (Produto, Pedido, Usuario)
│   ├── pages/           # Telas (Comprador, Login, Admin, Estoque, Adicionar, Sobre)
│   └── services/        # Comunicação HTTP com o json-server e autenticação
├── assets/              # Imagens locais dos produtos
└── environments/        # Configurações de ambiente e limites de alerta de estoque
db.json                  # Banco de dados JSON local (produtos e pedidos)
```

---

## 👨‍💻 Autor

Desenvolvido por **Bruno Melo** — [GitHub](https://github.com/BrunoMelooo)