# 📋 Django Kanban Board (Trello Clone)

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Django](https://img.shields.io/badge/Django-4.x-green) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-cyan) ![Sortable.js](https://img.shields.io/badge/Sortable.js-Drag_%26_Drop-orange)

Uma plataforma de gestão de projetos baseada no método Kanban, inspirada no Trello. Este projeto permite a criação de quadros, listas e tarefas interativas com funcionalidade "Drag and Drop" (Arrastar e Soltar) assíncrona, construída em Django.

## 🚀 Funcionalidades Principais
* **Arquitetura Relacional:** Banco de dados estruturado em Quadros > Colunas > Tarefas.
* **Drag and Drop Nativo:** Movimentação de cartões entre colunas sem recarregar a página (via API Fetch e Sortable.js).
* **Interface Moderna:** UI limpa e responsiva criada com Tailwind CSS.
* **Segurança:** Proteção CSRF em todas as requisições assíncronas.

## 🛠️ Tecnologias Utilizadas
* **Backend:** Python, Django, SQLite (Pode ser migrado para PostgreSQL).
* **Frontend:** HTML5, Tailwind CSS (via CDN), JavaScript Vanilla.
* **Bibliotecas Extras:** Sortable.js (para interatividade na UI).

## ⚙️ Como rodar o projeto localmente

1. Clone este repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/django-kanban.git
