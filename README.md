# Achados e Cia: vitrine de ofertas

Site estático com as ofertas do dia do Achados e Cia: produtos com desconto do Mercado Livre, da Amazon e da Shopee,
selecionados ao longo do dia. Fica no ar em [ofertas.achadoecia.com.br](https://ofertas.achadoecia.com.br),
servido pelo GitHub Pages.

## Como funciona

```
ofertas.json ──> GitHub Pages ──> navegador (index.html)
```

A página não tem servidor nem banco de dados por trás. Toda a informação vem de um arquivo `ofertas.json` neste
repositório, que é atualizado ao longo do dia por um processo interno. A página busca esse arquivo ao abrir e de
novo a cada 5 minutos, sem precisar recarregar.

## Arquivos

| Arquivo          | O que é                                                              |
|------------------|----------------------------------------------------------------------|
| `index.html`     | A página inteira: HTML, CSS e JavaScript num arquivo só              |
| `ofertas.json`   | Lista de ofertas do dia (gerada automaticamente, não editar à mão)   |
| `destaques.json` | Seção de destaques (também gerada automaticamente)                   |
| `logo.webp`      | Logo                                                                 |
| `CNAME`          | Domínio próprio para o GitHub Pages                                  |

## Formato do `ofertas.json`

```json
{
  "atualizado": 1798217751859,
  "ofertas": [
    {
      "id": "242",
      "titulo": "Ventilador de coluna 40 cm",
      "loja": "mercadolivre",
      "preco": 149.9,
      "precoAntes": 229.9,
      "desconto": 35,
      "categoria": "Casa",
      "link": "https://...",
      "imagem": "https://...",
      "data": 1798217451859
    }
  ]
}
```

Datas em milissegundos (epoch). `loja` é `mercadolivre`, `amazon` ou `shopee`. `precoAntes` e `desconto` podem vir
nulos quando o preço antigo não é conhecido.

## O que a página faz

- Busca por texto, filtro por loja, por categoria e por desconto mínimo, e ordenação.
- Botões de loja sempre visíveis com a contagem de ofertas de cada uma.
- Faixa no topo com números reais (quantas ofertas no ar, maior desconto do momento).
- Destaque da oferta com maior desconto.
- Paginação de 24 em 24 para não pesar no celular.
- No celular, botão fixo no rodapé para a comunidade no WhatsApp.

## Algumas decisões

**Sem framework e sem build.** A página é pequena e muda pouco. Um arquivo só deixa o deploy trivial (subir o
`index.html`) e não tem dependência para atualizar.

**Leve para celular.** Fontes do sistema em vez de fontes da web, imagens com `loading="lazy"`, paginação no lugar
de rolagem infinita e nada de bibliotecas externas.

**Cache do GitHub Pages.** O Pages entrega os arquivos com cache de alguns minutos. A página pede o JSON com um
parâmetro que muda a cada minuto (`ofertas.json?t=...`) e `cache: 'no-store'`, para não mostrar lista velha.

**Só ofertas do dia.** A página descarta sozinha o que passou de 24 horas, mesmo que o arquivo ainda traga, e refaz
esse corte toda vez que busca a lista de novo.

**Preferências do visitante.** Os filtros escolhidos ficam no `localStorage`, sempre dentro de `try/catch`, porque
alguns navegadores bloqueiam o armazenamento (aba anônima, por exemplo) e a página não pode quebrar por isso.

**Acessibilidade.** Botões de filtro com `aria-pressed`, rótulos nos botões só com ícone, contraste revisado e as
animações desligam quando o sistema pede menos movimento (`prefers-reduced-motion`).

## Rodando localmente

Qualquer servidor estático serve. Abrir o arquivo direto no navegador não funciona porque o `fetch` do JSON é
bloqueado em `file://`.

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Sobre os links

Alguns links são de afiliado: o preço para quem compra é o mesmo da loja, e a loja paga uma comissão pela
indicação. A compra é feita sempre no site oficial da loja.
