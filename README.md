# Convert Money

Conversor entre real, dólar, euro, libra e bitcoin, feito com JavaScript puro.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**[Acesse online](https://kauacarrijo.github.io/currency-converter/)**

![Tela do projeto Convert Money](docs/preview.jpg)

## Funcionalidades

- Conversão entre quaisquer duas das cinco moedas
- Valores formatados no padrão de cada moeda com `Intl.NumberFormat`
- Bandeira, nome e exemplo de preenchimento mudam conforme a moeda escolhida
- Resultado recalculado ao trocar de moeda

## Como funciona

As taxas ficam em um único objeto, com o dólar como referência. Todo valor é convertido primeiro para dólar e depois para a moeda de destino, então adicionar uma moeda não exige uma taxa para cada par:

```js
const valorConvert = (valorOriginal / taxaDe) * taxaPara
```

## Como executar

```bash
git clone https://github.com/kauacarrijo/currency-converter.git
cd currency-converter
```

Não há dependências para instalar: basta abrir o `index.html` no navegador.

## Limitações e próximos passos

- As taxas são fixas no código e servem só para demonstração; o próximo passo é buscá-las em uma API de câmbio
- O campo aceita apenas números sem separador de milhar e com ponto decimal (ex.: `1000.50`)

## Sobre

Projeto desenvolvido durante os estudos no [DevClub](https://devclub.com.br).
