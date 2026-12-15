# Arquitetura de sistemas de IA

Ebook em português do Brasil sobre arquitetura de sistemas com modelos de linguagem. O site é estático, feito com [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), e publicado em [https://alissoncruz.github.io/news-ai/](https://alissoncruz.github.io/news-ai/).

## Rodar localmente

É preciso Python 3.11 ou superior.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Abra [http://127.0.0.1:8000](http://127.0.0.1:8000).

O mesmo comando do CI, que falha se houver aviso:

```bash
mkdocs build --strict
```

A data no rodapé de cada página vem do último commit daquele arquivo. Por isso o build usa o histórico git.

## Adicionar um capítulo

1. Crie o Markdown na pasta da seção: `docs/fundamentos/`, `docs/rag/`, `docs/agentes/` ou `docs/producao/`.
2. Inclua a página em `nav` no `mkdocs.yml`, na ordem de leitura.
3. Capítulo ainda sem texto: comece com o aviso `Em breve`, no mesmo formato das páginas já reservadas.
4. Rode `mkdocs serve` e confira a navegação, a busca, os diagramas e o rodapé.
5. Abra um pull request para `main`.

Cada push na `main` dispara o workflow `.github/workflows/pages.yml`, que faz o build e publica no GitHub Pages com `actions/deploy-pages`. Em **Settings > Pages**, a fonte do site precisa ser **GitHub Actions**.

## O que fica de fora do workflow

O deploy publica o HTML. Não há geração de PDF: um plugin de PDF puxa um navegador ou o WeasyPrint e é a parte que mais quebra o build sem melhorar a leitura no celular, que é o formato do dia a dia.
