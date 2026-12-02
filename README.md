# Easy Edital — gerador de editais de licitação

Aplicação web em **Python/Flask** que automatiza a criação de editais de licitação. O usuário preenche um formulário guiado e o sistema gera o edital pronto em **Word (.docx)**, a partir de um modelo padrão com as cláusulas aplicáveis.

> **Resultado:** redução de cerca de **30% no tempo de elaboração** dos editais, com menos erros manuais e um padrão único de documento.

*English summary: Flask web app that automates the drafting of Brazilian public procurement notices ("editais"). Users fill in a guided form and the app generates a ready-to-use .docx from a standard template, cutting drafting time by about 30%.*

---

## O problema

Montar um edital à mão significa copiar um documento antigo, trocar dados em dezenas de pontos e decidir quais cláusulas entram (habilitação, qualificação econômico-financeira, tipo de participação etc.). É um trabalho lento, repetitivo e fácil de errar.

## A solução

- **Formulário guiado:** os dados do processo (número, órgão, modalidade, objeto, datas, local de abertura) são preenchidos uma única vez.
- **Cláusulas condicionais:** conforme as opções escolhidas, o sistema inclui ou omite os blocos de texto correspondentes.
- **Geração automática do .docx:** os marcadores do modelo (`{{ campo }}`) são substituídos pelos dados informados, com **python-docx** e **docxcompose**.
- **Edição e nova versão:** um edital salvo pode ser editado e gerado de novo.
- **Controle de acesso:** login de usuários, e cada pessoa vê e baixa apenas os próprios editais.
- **Painel de administração:** visão de todos os editais, gestão de usuários e perfis (usuário/administrador).

## Tecnologias

| Camada | Ferramentas |
|---|---|
| Back-end | Python 3.11, Flask, Flask-Login, Flask-WTF (formulários e proteção CSRF), Flask-Bcrypt (hash de senhas) |
| Banco de dados | SQLAlchemy — SQLite em desenvolvimento, PostgreSQL em produção |
| Documentos | python-docx, docxcompose |
| Front-end | Templates Jinja2 + HTML/CSS |
| Deploy | Gunicorn, Render (Procfile) |

## Como rodar localmente

```bash
git clone https://github.com/Flavio-Ibelli/edital-app.git
cd edital-app
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Acesse `http://127.0.0.1:5000`. Em produção, defina a variável `DATABASE_URL` para usar PostgreSQL.

## Próximos passos

- [ ] Ler `SECRET_KEY` e credenciais iniciais de variáveis de ambiente (sem valores fixos no código)
- [ ] Desativar o modo debug fora do ambiente local
- [ ] Organizar os templates na pasta `templates/` e adicionar testes automatizados
- [ ] Exportar também em PDF

## Autor

**Flávio Augusto Silva Ibelli de Araújo** — Desenvolvedor de Sistemas e Banco de Dados, formando em Segurança Cibernética (FIAP).
[LinkedIn](https://www.linkedin.com/in/flavio-ibelli) · [GitHub](https://github.com/Flavio-Ibelli)
