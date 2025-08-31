# Web Scraper de Parágrafo com Ruby e Nokogiri

Este é um projeto simples de Web Scraping desenvolvido em Ruby como parte de um desafio de programação. O script se conecta ao site `example.com`, analisa seu conteúdo HTML e extrai o texto contido na primeira tag de parágrafo (`<p>`).

## Objetivo

O objetivo principal é demonstrar de forma prática o processo de:
1.  Realizar uma requisição HTTP para obter o conteúdo de uma página.
2.  Analisar ("parsear") o documento HTML.
3.  Buscar e extrair o conteúdo de um elemento específico (uma tag).

## Tecnologias Utilizadas

* **Ruby**: Linguagem de programação base.
* **Nokogiri**: Gem para analisar HTML e XML.
* **Net::HTTP**: Biblioteca padrão do Ruby para fazer requisições HTTP/S.

## Pré-requisitos

Antes de rodar o projeto, você precisa ter:
* [Ruby](https://www.ruby-lang.org/pt/) instalado em sua máquina.
* A gem **Nokogiri** instalada.

Caso não a tenha, instale com o seguinte comando no seu terminal:
```sh
gem install nokogiri
```

Como Rodar o Projeto

- Clone o repositório (ou simplesmente baixe o arquivo .rb).

- Navegue até a pasta onde o arquivo está localizado através do seu terminal.

- Execute o script com o comando:

```
ruby seu_script.rb
```

(substitua seu_script.rb pelo nome que você deu ao seu arquivo)

---
### Resultado Esperado

Ao executar o script, o conteúdo da primeira tag <p> do site example.com será impresso no seu terminal:

```
This domain is for use in illustrative examples in documents. You may use this domain in literature without prior coordination or asking for permission.
```

