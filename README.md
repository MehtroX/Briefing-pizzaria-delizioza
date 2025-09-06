# Breafing Pizzaria Delizioza

## 1) Contexto e Objetivo.
**Objetivo do produto** Plataforma web/mobile para pedidos de pizza com entrega ou retirada, pagamento online e rastreamento do pedido.
**Proprosito de Valor:** Reduzir o tempo médio de pedido, diminuir erros de comunicação e aumentar ticket médio via combos/cupons.

## 2) Público alvo e Personas
  **Cliente Final(João):** Realiza 3-4 pedidos/mês, busca praticidade e cupons.
  **Atendente:** Monitora a fila, resolve exceções.
  **Gestor:** Acompanha vendas, tempo de preparo e satisfação.
  **Entregador:** Recebe rota e registra comprovação de entrega.

  ## 3) Processo atual e dores
  Pedidos são feitos por whatsapp/telefone -> erros de sabor/endereço/troco. fila em picos, nenhuma visibilidade de status, checkout demorado.

  ## 4) Escopo do MVP
  Catálogo (sabores, tamanhos, adicionais), Carrinho, Checkout(Endereço + pagamento), Pedidos(Status)
  Cupons, Admin básico(cardápio, horários, preços, cupons, taxa por zona(perímetro).

  ## Regras de Negócio
  1. Pedido só é finalizado com **Endereço válido** (CEP+Número).
  2. **Área de entrega por zona:** (21/22) com taxas diferentes.
  3. **Horário de Funcionamento** Aceita pedidos apenas no intervalo configurado.
  4. **Tamanho:** (P/M/G) altera preço e tempo de forma.
  5. **Adícionais:** Borda recheada soma R$8,00 por pizza.
  6. **Cupons:** Não cumulátivos.
  7. **Tempo estimado** = preparo + fila + entrega por zona (exibir ao cliente).
  8. **Pagamento online:** captura imediata, **PIX** confirmação automática.
  9. **Estoque crítico:** Falta de ingredientes torna sabor indisponivel
  10. **Pedido mínimo** para entrega (ex.R$30,00).
  11. **Retirada no balcão** sem taxa; exigir **código de retirada**.
  12. **Cancelamento:** Até 2 min após pagamento é automático; depois, via atendente.

## 6) Requisitos Funcionáis
**Pedidos** status -> Recebido -> Em preparo -> Sáiu para entrega -> Entregue.
**Catalogo** Listar os sabores, tamanhos, combos, busca por ingredientes.
**Carrinho** Alterar quantidades, adicionais, observações.
**Endereço** CEP auto-preenchimento, multiplos endereços salvos.
**Pagamento** Cartão (Gateway) e **PIX** (QR + comfirmação), pegar na retirada.
**Cupons** Válidação, cálculo e auditoria de uso.
**Admin:** Cardápio, preços, horários, cupons, taxa por zona, fila de pedidos.
**Notificações**  e-mail/whatsapp ao mudar de status.

## 7) Requisitos não funcionais
**Perfomance:** resposta < 1s, pico de **100 pedidos/min** em promoções.
**Segurança:** LGPD (Consentimento/privacidade).
**Disponibilidade** 99.50% no horário de funcionamento; **backup diário**
**Compatibilidade:** Responsivo (mobile-first), navegadores modernos.
**Oberservabilidade:** Logs de auditoria (pagamentos, cupons)

## 8) Integrações
Pagamentos (Gateway + **PIX**), CEP/Mapas (validação e zona), mensageria(whatssapp/smtp).

## Cronograma
**Sprint 1 (2 sem.)** Catálogo + Carrinho.
**Sprint 2 (2 sem.)** Checkout + Pagamento.
**Sprint 3 (2 sem.)** Pedidos + Admin + Métricas.
**Go-Live** (soft launch).

## Backlog Inicial
1. Como cliente **Listar pedidos**
2. Como cliente **Filtrar Pizzas**
3. Como cliente **Adicionar/Remover pizzas**
4. Como cliente **Aplicar Cupom**
5. Como cliente **Calcular taxa/tempo por zona**
6. Como cliente **Salvar Endereço**
7. Como cliente **Pagar com PIX**
8. Como cliente **Acompanhar status**
9. Como admin **Gerenciar cardápio**
10. Como admin **Definir taxa por zona**
11. Como admin **Criar cupons**
12. Como atendente **cancelar pedido**
