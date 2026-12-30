# Reuniões de descoberta do domínio — AlgaShop

Documento baseado nas reuniões entre o gerente de e-commerce e o arquiteto de software. Fonte: [documento original no Notion](https://app.notion.com/p/44531a5415e780678b11e33af2e37227).

## Primeira reunião — Visão geral do negócio

### Modelo de negócio e objetivos do e-commerce

A AlgaShop é uma varejista tradicional com muitos anos de atuação, que vende produtos selecionados e foca em qualidade. Possui lojas físicas e entende que o canal online é fundamental para crescer.

A seleção de produtos é um diferencial competitivo. O time de catálogo de produtos é qualificado para fazer a curadoria e escolhe cuidadosamente o que será vendido.

### Subdomínios identificados

- **Catálogo de Produtos — Core:** área que representa o diferencial competitivo da empresa.
- **Vendas e Cobranças — Supporting:** áreas importantes que apoiam o funcionamento do negócio, classificadas assim a princípio.
- **Entregas — Generic:** as entregas são realizadas por uma empresa terceira contratada. Trata-se de uma atividade considerada uma commodity.
- **Processamento de Pagamentos — Generic:** a empresa já utiliza o serviço de uma terceira, a Fast Pay, mesmo antes de possuir um e-commerce.

## Segunda reunião — Catálogo de produtos e vendas

### Catálogo de produtos

Um time de curadoria gerencia o catálogo e define quais produtos entram na loja, como são descritos e como são categorizados. Cada produto possui uma categoria. O time não se envolve com vendas: cuida do que estará disponível no portfólio.

O time também gerencia o estoque. No contexto de catálogo, o produto contempla:

- Nome;
- Categoria;
- Quantidade em estoque;
- Marca;
- Preço normal;
- Preço de oferta.

![Contexto de catálogo de produtos](reunioes-descoberta-dominio-algashop-imagens/01-catalogo-produtos.png)

### Jornada de vendas

O cliente acessa a loja, coloca produtos no carrinho de compras e, ao concluir, realiza o pedido.

![Contextos de vendas e catálogo](reunioes-descoberta-dominio-algashop-imagens/02-vendas-e-catalogo.png)

O conceito de produto aparece tanto no catálogo quanto na emissão de pedidos. No contexto de vendas, trata-se do mesmo produto do catálogo, porém com menos informações.

Os representantes de vendas recebem comissões com base em regras, mas a empresa não deseja automatizar esse processo por enquanto.

![Produtos, vendas e comissionamento](reunioes-descoberta-dominio-algashop-imagens/03-produtos-e-comissionamento.png)

## Terceira reunião — Cobrança e pagamento

Quando o cliente finaliza um pedido, a AlgaShop gera uma fatura para cobrá-lo. A fatura contém, entre outras informações, código, valor total e itens cobrados. Essas informações são obtidas do pedido: a fatura reflete várias informações dele, mas não todas.

No contexto de cobranças, quem paga a fatura é chamado de **pagador**.

Por enquanto, a única forma de pagamento é cartão de crédito. Os dados básicos do cartão ficam vinculados à fatura, e a AlgaShop utiliza o gateway de pagamento Fast Pay.

![Cobranças e processamento de pagamentos](reunioes-descoberta-dominio-algashop-imagens/04-cobrancas-e-pagamentos.png)

## Quarta reunião — Entregas e controle de acesso

### Frete e entregas

A tarifa de envio depende do destino do pedido. Uma empresa parceira é responsável pelo cálculo: depois que o cliente informa o endereço, a AlgaShop envia os dados de entrega ao sistema terceiro, que retorna o valor do frete e o prazo estimado de entrega.

Essas informações devem ser salvas no pedido, pois serão consultadas ao fechá-lo.

### Controle de acesso

A solução atual de controle de acesso da empresa é considerada ultrapassada. A AlgaShop precisa de uma solução moderna e poderá avaliar entre utilizar um sistema de mercado ou desenvolver um próprio. A empresa possui uma equipe interna com boa experiência em segurança.

![Entregas, identidades e demais contextos](reunioes-descoberta-dominio-algashop-imagens/05-entregas-e-identidades.png)

## Mapeamento de contextos

Ao final das entrevistas, foi elaborado um desenho de *context mapping* mostrando como os contextos se relacionam.

![Mapeamento de contextos da AlgaShop](reunioes-descoberta-dominio-algashop-imagens/06-mapeamento-de-contextos.png)
