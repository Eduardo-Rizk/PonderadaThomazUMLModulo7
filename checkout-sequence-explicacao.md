# Checkout de Ingressos com Pagamento e Emissão

Transação escolhida: finalizar a compra de ingressos. Ela envolve pelo menos os seguintes componentes de back‑end: API Gateway, Lambdas (Checkout e FinalizePurchase), Serviço de Carrinho (Postgres), Serviço de Ingresso (DynamoDB), Serviço de Compra (integra com o Provedor de Pagamento externo) e Fila SQS.

## Visão geral
O usuário clica em “Finalizar compra”. O frontend (CloudFront/S3) faz `POST /checkout` no API Gateway. A Lambda Checkout orquestra validações, reserva de estoque e criação da cobrança. A resposta síncrona entrega o `redirectUrl` do pagamento. Após a aprovação do pagamento (webhook), outra Lambda finaliza a emissão dos ingressos, limpa o carrinho e confirma o pedido.

O diagrama em PDF está em `artefatos/uml/checkout-sequence.pdf` (a explicação resumida também está como legend no próprio diagrama).

## Passo a passo (síncrono)
1. Navegador -> CloudFront -> API Gateway: `POST /checkout` com o identificador do usuário (cookie/JWT) e os itens do carrinho.
2. API Gateway -> Lambda Checkout: invocação com o payload da requisição.
3. Lambda Checkout -> Serviço Carrinho -> Postgres: leitura dos itens atuais do carrinho e totais. Retorna itens consolidados.
4. Lambda Checkout -> Serviço Ingresso -> DynamoDB: tentativa de reserva de estoque (hold com TTL). Se algum item não tiver estoque, o fluxo encerra com `409 CONFLICT` ao cliente.
5. Se houver estoque para todos os itens: Lambda Checkout -> Serviço de Compra -> Provedor de Pagamento: criação de cobrança; recebe `paymentId` e `redirectUrl`.
6. Lambda Checkout -> API Gateway -> Navegador: resposta `201 Created` com `pedidoId` e `redirectUrl` para o usuário prosseguir com o pagamento.

## Passo a passo (assíncrono pós-pagamento)
7. Provedor de Pagamento -> Serviço de Compra: envio do webhook de confirmação (pagamento aprovado). O serviço valida assinatura e dados do evento.
8. Serviço de Compra -> SQS: publicação da mensagem `PaymentConfirmed(orderId)`.
9. SQS -> Lambda FinalizePurchase: disparo do processamento assíncrono.
10. Lambda FinalizePurchase -> Serviço Ingresso -> DynamoDB: emissão definitiva (conversão da reserva em ingresso emitido e associação ao usuário).
11. Lambda FinalizePurchase -> Serviço Carrinho -> Postgres: limpeza dos itens do carrinho.
12. Lambda FinalizePurchase -> Serviço de Compra: atualização do pedido para `confirmed` e finalização do fluxo.

