---
name: azul-fidelidade
description: Azul Fidelidade, o programa de pontos da Azul (antigo TudoAzul). Resgates dinamicos em voos Azul, incluindo os diretos de Campinas VCP para Fort Lauderdale FLL e Orlando MCO, como ler a fonte azul no Seats.aero, quando pagar o trecho domestico em dinheiro em vez de pontos, crianca sem desconto, transferencias de Livelo e Esfera, valor do milheiro em reais. Use para qualquer resgate Azul Fidelidade, TudoAzul, Azul com pontos, pontos Azul, Campinas para Orlando ou Fort Lauderdale com pontos, transferir Livelo para Azul, milheiro Azul, voo Azul saindo do interior.
category: reference
summary: Azul Fidelidade (ex TudoAzul). Diretos VCP para FLL e MCO, fonte azul no Seats.aero, domestico em dinheiro vs pontos, crianca sem desconto, Livelo e Esfera, milheiro em reais.
---

# Azul Fidelidade

Programa de fidelidade da Azul, antes chamado TudoAzul. Preço dinâmico. A Azul tem a maior malha regional do Brasil e voos diretos de Campinas (VCP) para Fort Lauderdale (FLL) e Orlando (MCO), por isso é a opção natural para quem mora em cidades atendidas só pela Azul.

Todo fato carrega um rótulo de confiança. Confirme em voeazul.com.br antes de transferir pontos. Nunca preencha um preço de memória.

Responda ao usuário em português do Brasil quando ele escrever em português.

## Passo 1. Buscar

1. **Seats.aero, fonte `azul`.** Dados em cache. Siga o `seats-aero` e o `lessons-learned`. A fonte mostrou trechos domésticos (JPR para VCP) e internacionais (VCP para MCO, FLL para VCP), com taxas em reais. VERIFIED (consulta de 2026-12). O Seats.aero marcou `unknown_seat_count`: confirme assentos para o grupo todo no site.
2. **Diretos para os EUA.** VCP para MCO (AD8706, AD8708) e VCP para FLL (AD8704), FLL para VCP (AD8705). LIKELY (horários de 2026-12, mudam por temporada).
3. **Validação final em voeazul.com.br**, com o grupo completo.

## Passo 2. Doméstico com pontos ou em dinheiro

- Em 2026-12, JPR para VCP direto custava 77 mil pontos por trecho por pessoa, contra cerca de R$ 1.490 por pessoa ida e volta em dinheiro. Com milheiro de R$ 14, os pontos saíam mais caros. VERIFIED (Seats.aero e Skiplagged).
- **Regra:** calcule o custo em reais dos pontos antes de usar. Trechos domésticos curtos e caros em pontos costumam valer mais em dinheiro.

## Passo 3. Regras que mudam a conta

- **Criança paga pontos cheios.** LIKELY.
- **Mala.** Depende da tarifa emitida. Confira na tela de emissão. UNVERIFIED.
- **Itinerários em dinheiro da Azul para os EUA** às vezes passam por Confins (CNF) com esperas de mais de 13 h. Diga o tempo total e compare com GRU via LATAM ou Smiles. VERIFIED (busca de 2026-12).

## Passo 4. De onde vêm os pontos

- **Livelo para Azul Fidelidade** e **Esfera para Azul Fidelidade**, 1 para 1 sem bônus. LIKELY. Bônus de transferência frequentes, maiores para quem assina o Clube Azul. LIKELY.
- **Parceiras.** A Azul tem parcerias com TAP e United, entre outras. LIKELY. Confirme a lista atual no site.
- Esses caminhos NÃO estão em `data/transfer-partners.json`, que cobre só moedas dos EUA. Confirme ao vivo.

## Passo 5. Valor em reais

Use `data/br-milheiro.local.json` se existir (modelo em `data/br-milheiro.example.json`). Se não existir, pergunte uma vez o custo do milheiro.

1. **Custo do resgate** = pontos totais ÷ 1000 × custo do milheiro + taxas.
2. **Valor obtido por milheiro** = (preço em dinheiro da mesma viagem − taxas) ÷ pontos × 1000.

Exemplo de 2026-12 (2 adultos e 1 criança, março de 2027): VCP para MCO por 100 mil mais R$ 300 e FLL para VCP por 135 mil mais R$ 194, por pessoa. Total de cerca de R$ 11.350 com milheiro de R$ 14, mais R$ 4.472 do doméstico em dinheiro, ou cerca de R$ 15.800. Perdeu para o bilhete único LATAM em milhas (cerca de R$ 14.031) e para a Smiles via GRU.

## O que esta skill NÃO cobre

- Status Azul e Clube Azul em detalhe.
- Taxas de remarcação e cancelamento, que devem ser lidas nas condições da tarifa.
