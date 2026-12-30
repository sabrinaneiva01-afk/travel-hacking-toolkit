---
name: latam-pass
description: LATAM Pass, o programa de milhas da LATAM. Resgates dinamicos em voos LATAM e parceiras, tarifas Light, Standard, Full e Premium e o que cada uma inclui (Standard internacional com mala de 23 kg), bilhete unico saindo de cidades do interior com conexao em GRU, como ler a fonte latam no Seats.aero e o que ela nao cobre, crianca sem desconto, transferencias de Livelo e Esfera, valor do milheiro em reais. Use para qualquer resgate LATAM Pass, LATAM com milhas, milhas LATAM, tarifa Light ou Standard com milhas, emitir LATAM para Miami ou Orlando com milhas, transferir Livelo para LATAM Pass, milheiro LATAM, passagem com milhas saindo do Brasil.
category: reference
summary: LATAM Pass. Tarifas Light, Standard, Full e Premium, bilhete unico com conexao em GRU, limites do Seats.aero, crianca sem desconto, Livelo e Esfera, milheiro em reais.
---

# LATAM Pass

Programa de fidelidade da LATAM. Preço dinâmico, tarifas por família (Light, Standard, Full, Premium Economy) e uma malha doméstica grande, que permite **bilhete único em milhas saindo de cidades do interior** com conexão em GRU. Isso dá proteção de conexão que Smiles e Avios raramente oferecem a quem mora longe dos hubs.

Todo fato carrega um rótulo de confiança. Confirme em latampass.latam.com antes de transferir pontos. Nunca preencha um preço de memória.

Responda ao usuário em português do Brasil quando ele escrever em português.

## Passo 1. Buscar

1. **Seats.aero, fonte `latam`.** Dados em cache. Siga o `seats-aero` e o `lessons-learned`: puxe TODOS os programas primeiro. A fonte mostrou GRU para MCO direto e MCO para GRU direto, com seat count e taxas em reais. VERIFIED (consulta de 2026-12).
2. **O Seats.aero NÃO mostra o bilhete único a partir de cidades pequenas.** Ji-Paraná para Miami, por exemplo, só aparece no site da LATAM. Para essas rotas, peça ao usuário um print da busca no site ou some trecho doméstico e internacional, deixando claro que o preço real do bilhete único pode ser diferente. VERIFIED (2026-12, JPR para MIA só no site).
3. **Preço no site.** O site mostra o preço por passageiro e o total por passageiro ida e volta. Multiplique pelo número de pessoas.

## Passo 2. Tarifas e o que incluem

| Tarifa | Mala despachada internacional | Observação |
|---|---|---|
| Light | Nenhuma | A mais barata. Mala é paga à parte |
| Standard | 1 de 23 kg | Confirmado pelo usuário em 2026-12 para voo internacional. VERIFIED |
| Full e Premium | Mais flexibilidade e benefícios | Confira as condições no site. UNVERIFIED |

- **Sempre compare Light com Standard** quando o usuário precisa de mala. A diferença em milhas costuma ser menor que o preço de 1 mala por trecho por pessoa.
- **Tarifa sem reembolso** é comum no Standard. Confirme as datas antes de emitir.
- **Criança paga milhas cheias.** LIKELY. Bebê de colo paga taxa.

## Passo 3. De onde vêm as milhas

- **Livelo para LATAM Pass** e **Esfera para LATAM Pass**, 1 para 1 sem bônus. LIKELY. Bônus de transferência aparecem com frequência. LIKELY.
- Esses caminhos NÃO estão em `data/transfer-partners.json`, que cobre só moedas dos EUA. Confirme ao vivo.
- **Parceiras.** A LATAM tem parceria com Delta e Qatar, entre outras. LIKELY. Voo LATAM também pode ser emitido com Avios (veja `avios`, que cobre a tabela fixa da Finnair com LATAM e o preço via British Airways). Em 2026-12, GRU para MIA direto na LATAM custou 45.500 Avios British mais cerca de US$ 70 por trecho. VERIFIED (Seats.aero e site da British).

## Passo 4. Valor em reais

Use `data/br-milheiro.local.json` se existir (modelo em `data/br-milheiro.example.json`). Se não existir, pergunte uma vez o custo do milheiro.

1. **Custo do resgate** = milhas totais ÷ 1000 × custo do milheiro + taxas.
2. **Valor obtido por milheiro** = (preço em dinheiro da mesma tarifa, com mala se o resgate inclui mala − taxas) ÷ milhas × 1000.
3. Compare a tarifa em milhas com a tarifa em dinheiro **equivalente**. Standard em milhas contra Light em dinheiro esconde o custo da mala.

Exemplo de 2026-12 (2 adultos e 1 criança, Ji-Paraná para Miami, 2 a 12 de março de 2027, bilhete único Standard): 191.902 milhas mais R$ 263,36 por pessoa, ou 575.706 milhas mais R$ 790 no total. Com milheiro de R$ 23 deu cerca de R$ 14.031, contra R$ 14.747 em dinheiro na tarifa sem mala. Com a mala incluída, o resgate ficou entre R$ 2.700 e R$ 3.700 melhor que o dinheiro.

## Passo 5. Riscos que sempre devem ser ditos

- Itinerários longos saindo do interior (20 h ou mais com conexão longa em GRU). Diga o tempo total.
- Tarifa sem reembolso. Datas, nomes e documentos conferidos antes de emitir.
- Passaporte e visto válidos para a data da viagem.

## O que esta skill NÃO cobre

- Status LATAM Pass e upgrades em detalhe.
- Valores de taxas de remarcação e cancelamento, que mudam e devem ser lidos nas condições da tarifa.
