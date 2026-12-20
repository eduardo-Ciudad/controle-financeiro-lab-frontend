<div align="center">

<a href="https://controle-financeiro-lab.vercel.app"><img src="docs/hero.jpg" alt="Landing page do Controle Financeiro" width="100%"></a>

# Controle Financeiro · Frontend

**Interface do sistema multi tenant de gestão financeira para pequenos negócios**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

![Status](https://img.shields.io/badge/status-em_produção_para_cliente-16A34A?style=flat-square)

[Demo](https://controle-financeiro-lab.vercel.app) · [API](https://github.com/eduardo-Ciudad/controle-financeiro-lab) · [CiudadLab](https://ciudadlab.com.br)

</div>

<br>

<table align="center">
  <tr>
    <td align="center"><strong>0</strong><br><sub>dependências e build</sub></td>
    <td align="center"><strong>17</strong><br><sub>páginas</sub></td>
    <td align="center"><strong>Dark</strong><br><sub>design system em CSS Variables</sub></td>
    <td align="center"><strong>LGPD</strong><br><sub>páginas legais e consentimento</sub></td>
  </tr>
</table>

## Sobre

Interface web do [Controle Financeiro](https://github.com/eduardo-Ciudad/controle-financeiro-lab), meu primeiro freelance pago. Consome a API REST para gerenciar clientes, fornecedores, produtos, estoque, vendas e contas, com os fluxos completos de autenticação, páginas legais e banner de cookies.

## Funcionalidades

| Área | O que tem |
|---|---|
| **Landing page** | Apresentação do produto, funcionalidades e diferenciais |
| **Autenticação** | Login e cadastro com verificação de e-mail obrigatória, JWT e redirecionamento para o login quando o token expira |
| **Senha** | Alteração na área logada, aplicada só depois da confirmação por e-mail, e recuperação para quem está deslogado |
| **Dashboard** | Cards de receitas, despesas e saldo, resumo diário e navegação mensal |
| **Clientes** | Listagem, cadastro, edição e exclusão, com lançamentos no modelo conta corrente e extrato por mês |
| **Fornecedores** | Cadastro e lançamentos de compra com preço unitário por operação |
| **Produtos e estoque** | Catálogo e movimentações de entrada e saída |
| **Vendas** | Registro de vendas com baixa automática no estoque |
| **Contas pessoais** | Cadastro com parcelamento automático e navegação mensal |
| **Legal** | Termos de uso, política de privacidade e de cookies conforme a Lei 13.709/2018, com banner de consentimento |

## Decisões técnicas

**Sem framework e sem build.** HTML, CSS e JavaScript puro, publicados direto na Vercel. Cada página tem seu script, e o que é compartilhado fica em `api.js` (fetch com autenticação e tratamento de erros), `auth.js` (proteção de rotas, logout e menu mobile) e `components.js` (toasts e componentes reutilizáveis).

**Design system em CSS Variables.** Cores, tipografia, espaçamento e raio centralizados em `variables.css`, num tema escuro com fundos em camadas (`#0f1117`, `#1a1d27`, `#242836`) e verde esmeralda (`#10b981`) como cor de destaque. A fonte é a Inter.

**Consentimento sem biblioteca.** O banner de cookies é injetado em todas as páginas por JavaScript puro, com as opções "Aceitar todos" e "Apenas necessários", guardadas por 365 dias.

## Estrutura

```
├── index.html, login.html, registro.html, verificar.html
├── esqueci-senha.html, resetar-senha.html
├── alterar-senha.html, confirmar-alteracao-senha.html
├── dashboard.html, clientes.html, fornecedores.html
├── produtos.html, vendas.html, pessoal.html
├── termos-de-uso.html, politica-de-privacidade.html, politica-de-cookies.html
├── css/
│   ├── variables.css    Design tokens
│   ├── global.css       Reset e estilos base
│   ├── components.css   Botões, inputs, cards, toasts e spinners
│   ├── layout.css       Sidebar, topbar e layout da área logada
│   ├── pages.css        Páginas de autenticação
│   └── legal.css        Páginas legais
└── js/
    ├── api.js, auth.js, components.js, router.js, utils.js
    ├── cookie-consent.js
    └── dashboard.js, clientes.js, fornecedores.js, produtos.js, pessoal.js, vendas.js
```

## Como rodar

Não tem build nem dependências npm.

```bash
npx serve -l 5500
```

Ou abra o `index.html` com o Live Server do VS Code. A URL da API fica na constante `API_BASE` em `js/api.js`, apontando para a VPS (`https://controlefinanceirolab.duckdns.org`). Para desenvolvimento local, troque para `http://localhost:8080` e libere a origem do frontend no CORS do backend.

## Deploy

Hospedado na Vercel com deploy automático a partir deste repositório, sem comando de build e com a raiz do projeto como diretório de saída.

<br>

<div align="center">

Feito por **Eduardo** na [CiudadLab](https://ciudadlab.com.br) · [LinkedIn](https://www.linkedin.com/in/eduardociudadf) · [GitHub](https://github.com/eduardo-Ciudad)

</div>
