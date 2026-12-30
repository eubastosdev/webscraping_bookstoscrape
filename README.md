**Português** · [English](README.en.md)

# Book Scraper

Script em **Python** que coleta os livros da página inicial do [Books to Scrape](https://books.toscrape.com/), um site criado para praticar web scraping, e salva o resultado em uma planilha do Excel.

## O que o script faz

1. Baixa a página inicial com `urllib`
2. Localiza os 20 livros com BeautifulSoup
3. Extrai posição, título, avaliação, preço e link de cada um
4. Mostra os dados no terminal
5. Monta uma tabela com pandas e salva em `relatorio_livros.xlsx`

O repositório já inclui uma planilha gerada pelo script, para você ver o resultado sem executar nada.

## Tecnologias

Python 3 · BeautifulSoup · pandas · openpyxl

## Como executar

```bash
git clone https://github.com/eubastosdev/webscraping_bookstoscrape.git
cd webscraping_bookstoscrape

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install beautifulsoup4 pandas openpyxl
python scraper.py
```

Cada execução substitui o arquivo `relatorio_livros.xlsx`.

> Instale os pacotes com o comando acima, e não pelo `requirements.txt`: o arquivo lista `urllib`, que já vem com o Python e não existe no PyPI, então a instalação por ele falha.

## Exemplo de resultado

| posicao | titulo | avaliacao | preco |
| --- | --- | --- | --- |
| 1 | A Light in the Attic | Three | £51.77 |
| 2 | Tipping the Velvet | One | £53.74 |
| 3 | Soumission | One | £50.10 |

A planilha tem ainda a coluna `link`.

## Estrutura

```text
scraper.py               Coleta, tabela e exportação
relatorio_livros.xlsx    Planilha gerada pelo script
requirements.txt         Dependências
```

## Próximos passos

- [ ] Remover `urllib` e `urllib.request` do `requirements.txt`
- [ ] Corrigir a coluna `link`, que repete o trecho `catalogue/` no endereço
- [ ] Percorrer todas as páginas do catálogo
- [ ] Converter a avaliação (`One`, `Two`, `Three`...) em número
- [ ] Tratar erros de rede

## Uso responsável

O Books to Scrape existe para esse tipo de exercício. Antes de coletar dados de outros sites, confira o `robots.txt` e os termos de uso.

## Licença

Distribuído sob a licença MIT.

## Autor

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
