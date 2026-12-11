# Conversor de Moedas — BRL para USD e EUR

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

Conversor simples de Real (BRL) para Dólar (USD) e Euro (EUR), com cotação atualizada de uma API pública e tema claro/escuro.

> Exercício da **Aula 1 da Imersão DEV 2025 (Alura)**, evoluído com consumo de API, validação e troca de tema. É um projeto de estudo, não uma ferramenta financeira.

## Demonstração

- **Demo ao vivo:** https://math4ez.github.io/conversor-de-moedas/dist/
- ⚠️ A página inicial do repositório (`https://math4ez.github.io/conversor-de-moedas/`) **não** abre o conversor: como não há `index.html` na raiz, o GitHub Pages exibe a página do README. O aplicativo fica em `dist/`, e o link acima é o correto.

![Tela principal do conversor](docs/screenshots/tela-principal.png)

![Conversão de R$ 100,00 para dólar](docs/screenshots/conversao-realizada.png)

## O que o projeto faz

- Converte um valor em **BRL** para **USD** ou **EUR** (botões de seleção da moeda de destino).
- Busca a cotação atual na API pública [exchangerate-api.com](https://www.exchangerate-api.com/) (`/v4/latest/BRL`).
- Se a API estiver fora do ar, usa taxas fixas de fallback (USD 0,18 e EUR 0,16 por real) e avisa que o valor é aproximado.
- Valida a entrada (valor vazio, inválido ou menor/igual a zero) e mostra mensagem de erro.
- Formata o resultado na moeda de destino (`Intl.NumberFormat`).
- Alterna entre tema escuro e claro; a preferência é salva no `localStorage`.
- Converte também ao pressionar **Enter** no campo de valor.

## Tecnologias

- **HTML5** e **CSS3** (layout, gradientes, tema claro/escuro com variáveis CSS)
- **JavaScript** puro, sem build nem dependências
- **Font Awesome 6.4** (ícones, via CDN)
- API pública **exchangerate-api.com** (cotação; sem chave)

## Como rodar localmente

Não precisa instalar nada — é só HTML, CSS e JS estático.

```bash
git clone https://github.com/math4ez/conversor-de-moedas.git
cd conversor-de-moedas/dist
python3 -m http.server 8000
```

Depois abra http://localhost:8000 no navegador. Também funciona abrindo o arquivo `dist/index.html` direto no navegador, mas o ideal é servir por HTTP.

> É preciso estar online: a cotação vem da API e os ícones são carregados de CDN externa.

## Estrutura de arquivos

```text
conversor-de-moedas/
├── README.md
├── LICENSE.txt
└── dist/
    ├── index.html   # Estrutura da página (campo, botões de moeda, resultado)
    ├── script.js    # Tema, seleção de moeda e conversão via API (com fallback)
    └── style.css    # Estilos, gradientes e tema claro/escuro
```

## Limitações e observações

- Converte **somente de BRL para USD ou EUR** — não há outras moedas nem conversão inversa.
- As taxas de fallback (0,18 USD e 0,16 EUR) são valores fixos e ficam desatualizadas com o tempo; o resultado nesse caso é apenas aproximado.
- O `index.html` tem estrutura HTML duplicada (dois `<html>`/`<body>`, resto de exportação do CodePen) e referencia um `styles.css` inexistente além do `style.css` correto; funciona no navegador, mas o arquivo precisa de limpeza.
- Projeto de estudo: sem testes automatizados.

## Licença

© 2026 Matheus Brasil. Todos os direitos reservados. Este código é disponibilizado apenas para visualização no portfólio; não é permitido copiar, usar, modificar ou redistribuir sem autorização prévia.
