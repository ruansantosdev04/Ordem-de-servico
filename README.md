# Ordem de Serviço 📱🔧

Sistema simples de agendamento de reparo de celulares, feito com **Laravel 11**. O cliente da **RS Assistência Técnica** preenche os dados dele e do aparelho, e o pedido é salvo no banco **MySQL**.

![Capa](./docs/capa.jpg)

## ✨ Telas

| Tela | Rota | O que tem |
|------|------|-----------|
| **Agendamento** | `/Os` | Formulário com nome, CPF, telefone, modelo, marca e defeito do aparelho |
| **Confirmação** | `POST /cadastrar` | Salva o pedido e mostra "Cadastrado com sucesso" |
| **Login** | `/Ordem` | Tela de login (por enquanto só o visual) |

<p>
  <img src="./docs/1-agendamento.jpg" width="49%">
  <img src="./docs/2-agendamento-preenchido.jpg" width="49%">
</p>
<p>
  <img src="./docs/4-login.jpg" width="49%">
</p>

## ⚙️ Como funciona

![Como funciona](./docs/como-funciona.jpg)

## 🛠️ Tecnologias

- PHP 8.2 e Laravel 11
- Blade (com o componente `<x-header />`)
- Eloquent ORM
- MySQL / MariaDB
- Bootstrap 5.3

## ▶️ Como rodar

```bash
composer install
cp .env.example .env
php artisan key:generate
```

1. Crie o banco `projeto` no MySQL e importe o arquivo `projeto.sql` (ele já tem a tabela `cadastros` com todas as colunas).
2. Confira os dados de acesso ao banco no `.env` (por padrão, `root` sem senha).
3. Rode o servidor:

```bash
php artisan serve
```

4. Acesse `http://localhost:8000/Os`.
