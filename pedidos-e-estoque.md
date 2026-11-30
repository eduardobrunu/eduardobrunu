# Pedidos e estoque em projetos open source

Roteiro de exploração para comparar como duas plataformas tratam pedidos e disponibilidade de estoque. Use produtos e pedidos fictícios.

| Projeto original | Ambiente e código |
|---|---|
| [Bagisto](https://github.com/bagisto/bagisto) · Laravel | [Instalação](https://devdocs.bagisto.com/getting-started/installation.html) · [Módulo de estoque](https://github.com/bagisto/bagisto/tree/2.5/packages/Webkul/Inventory) |
| [Medusa](https://github.com/medusajs/medusa) · TypeScript | [Instalação](https://docs.medusajs.com/learn/installation) · [Módulo de estoque](https://docs.medusajs.com/resources/commerce-modules/inventory) |

## Bagisto · Do pedido à expedição

1. Cadastre um produto com duas unidades em uma origem de estoque.
2. Faça um pedido de uma unidade na loja e encontre o pedido na administração.
3. Gere a expedição e compare a quantidade disponível antes e depois. Registre em que etapa ela mudou.

## Medusa · Reserva da última unidade

1. Configure uma variante com estoque gerenciado, uma unidade disponível e venda sem estoque desabilitada.
2. Prepare dois carrinhos com a mesma variante e tente concluir os dois pedidos em paralelo.
3. Confira os resultados das requisições e inspecione as reservas. Registre quantos pedidos foram confirmados e quanto estoque ficou disponível.

Bagisto e Medusa são projetos de terceiros. Este roteiro descreve cenários de exploração. Os resultados dependem da versão e da configuração escolhidas.
