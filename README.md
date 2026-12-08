# Controle de Vendas

Produto digital da Luduranoficiall para registrar vendas e acompanhar o total do dia, do mês e o ticket médio, direto no navegador, sem instalar nada e sem criar conta.

## O que é

Uma página única que funciona como um caderno digital de vendas. Você registra cada venda com data, produto, quantidade, valor unitário, forma de pagamento e cliente, e acompanha o resultado em tempo real: quanto vendeu hoje, quanto vendeu no mês, quantas vendas foram feitas no período e qual é o ticket médio. Um gráfico simples mostra como as vendas se dividem entre Pix, cartão, dinheiro e boleto.

## Funcionalidades

- Registro de vendas com data, produto ou item, quantidade, valor unitário, forma de pagamento (Pix, Cartão, Dinheiro e Boleto) e nome do cliente, quando quiser informar.
- Indicadores no topo: total vendido hoje, total vendido no mês, número de vendas no período e ticket médio.
- Filtros por período (hoje, este mês ou tudo) e por forma de pagamento.
- Gráfico de barras com o total por forma de pagamento no período filtrado.
- Edição e exclusão de vendas já registradas.
- Impressão ou salvamento em PDF do controle de vendas.
- Dados salvos apenas no navegador do próprio usuário, com privacidade total.

## Como usar

Abra o arquivo index.html em qualquer navegador moderno, ou acesse a demonstração pública a partir da página de produtos da Luduranoficiall: https://www.luduranoficiall.com/produtos

1. Preencha a data, o produto, a quantidade, o valor unitário e a forma de pagamento.
2. Clique em Adicionar venda.
3. Veja os indicadores do topo e o gráfico por forma de pagamento se atualizarem na hora.
4. Use os filtros para conferir um período ou uma forma de pagamento específica.

## Como rodar localmente

Nenhuma instalação é necessária. Basta baixar o repositório e abrir o arquivo index.html no navegador. Para servir por um servidor local, qualquer servidor estático simples funciona, por exemplo:

```bash
python3 -m http.server 8000
```

Depois, acesse http://localhost:8000 no navegador.

## Tecnologias

Página única em HTML, CSS e JavaScript puro, sem dependências externas e sem etapa de build. Os dados ficam gravados no armazenamento local do navegador (localStorage), então o produto funciona offline depois do primeiro acesso e roda bem em celular e computador.

## Sobre

Desenvolvido pela Luduranoficiall, empresa de software de São José dos Campos, SP, com atendimento 100% remoto para todo o Brasil.
CNPJ MEI 65.222.435/0001-26
Site: https://www.luduranoficiall.com
WhatsApp: https://wa.me/5512996262600
E-mail: luduranoficiall167@gmail.com
