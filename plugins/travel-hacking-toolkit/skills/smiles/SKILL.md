---
name: smiles
description: Smiles, o programa de milhas da GOL. Resgates dinamicos em voos GOL e de parceiras (American Airlines, Copa, Avianca, Air France KLM e outras), como achar e validar no Seats.aero com a fonte smiles, taxas que o Seats.aero nao mostra, crianca paga milhas cheias, transferencias de Livelo e Esfera com bonus, Clube Smiles, valor do milheiro em reais e quando a Smiles ganha da LATAM Pass, da Azul Fidelidade e do dinheiro. Use para qualquer resgate Smiles, GOL com milhas, emitir American Airlines com Smiles, Copa ou Avianca com milhas, milhas Smiles, transferir Livelo para Smiles, bonus de transferencia Smiles, milheiro Smiles, passagem com milhas saindo do Brasil.
category: reference
summary: Smiles (GOL). Resgates em GOL e parceiras, validacao no Seats.aero, taxas fora do Seats.aero, crianca sem desconto, Livelo e Esfera, valor do milheiro em reais.
---

# Smiles

Programa de fidelidade da GOL. Preço dinâmico, muitas parceiras fora de aliança e alimentado principalmente por pontos de banco brasileiros (Livelo, Esfera) e compra de milhas em promoção. Costuma ser o programa com o **milheiro mais barato** do mercado brasileiro, o que o torna forte mesmo quando pede mais milhas que a concorrência.

Todo fato carrega um rótulo de confiança. Confirme em smiles.com.br antes de transferir pontos ou comprar milhas. Nunca preencha um preço de memória.

Responda ao usuário em português do Brasil quando ele escrever em português.

## Passo 1. Buscar

1. **Seats.aero, fonte `smiles`.** Dados em cache. Siga o `seats-aero` e o `lessons-learned`: puxe TODOS os programas primeiro e só depois filtre. VERIFIED (consulta de 2026-12, rota GRU e MCO para EUA).
2. **Saída do Brasil para os EUA:** busque a partir de GRU, VCP, BSB e também MAO quando o usuário mora no Norte. Para cidades pequenas (Ji-Paraná, Cacoal etc.) o Seats.aero quase nunca tem o trecho doméstico: some o trecho até o hub em separado.
3. **Parceiras que apareceram no Seats.aero com a fonte smiles:** American Airlines (MCO e MIA para GRU), Copa (via PTY), Avianca (via BOG). VERIFIED nos resultados de 2026-12. Outras parceiras (Air France KLM, Emirates, Turkish, Aerolíneas Argentinas e mais) são LIKELY. Confirme a lista atual em smiles.com.br.
4. **Taxas.** O Seats.aero costuma mostrar `unknown_taxes` e `$0.00` para a Smiles. Isso NÃO quer dizer taxa zero. Estime cerca de R$ 300 a R$ 700 por pessoa num ida e volta internacional saindo do Brasil (UNVERIFIED, varia por rota e companhia) e diga que é estimativa até o usuário conferir na tela de emissão.
5. **Validação final em smiles.com.br.** O preço em milhas muda várias vezes ao dia. Resultados com mais de 24 h de idade (`minutes_old` acima de 1440) precisam ser revistos antes de qualquer transferência.

## Passo 2. Regras que mudam a conta

- **Criança paga milhas cheias.** Não há desconto infantil nos resgates comuns. LIKELY. Bebê de colo paga taxa, não milhas.
- **Mala despachada.** Depende da companhia e da tarifa emitida. American, saindo do Brasil, costuma incluir 1 mala de 23 kg na cabine principal (LIKELY). Copa e Avianca: confira na tela de emissão (UNVERIFIED). Nunca prometa mala sem conferir.
- **Milhas + dinheiro.** A Smiles costuma oferecer pagar parte em reais. Compare o custo efetivo com o milheiro do usuário antes de aceitar.
- **Cancelamento e remarcação** têm taxa e regras por tarifa. Leia antes de emitir. UNVERIFIED para valores.
- **Sem hold de reserva.** Trate como programa sem bloqueio gratuito. Veja `award-holds`. LIKELY.

## Passo 3. De onde vêm as milhas

- **Livelo para Smiles** e **Esfera para Smiles**, ambos 1 para 1 sem bônus. LIKELY.
- **Bônus de transferência** frequentes, muitas vezes de 60% a 100% ou mais para quem tem Clube Smiles. LIKELY. Nunca transfira sem bônus se não houver urgência, e nunca transfira antes de ver o assento disponível.
- Esses caminhos NÃO estão em `data/transfer-partners.json`, que cobre só moedas dos EUA. Confirme o caminho e o bônus ao vivo no site da Livelo, da Esfera ou da Smiles.

## Passo 4. Valor em reais

Use o arquivo pessoal `data/br-milheiro.local.json` se existir (modelo em `data/br-milheiro.example.json`). Se não existir, pergunte uma vez quanto o usuário paga por mil milhas em cada programa.

1. **Custo do resgate em reais** = milhas totais ÷ 1000 × custo do milheiro + taxas.
2. **Valor obtido por milheiro** = (preço em dinheiro da mesma viagem − taxas do resgate) ÷ milhas × 1000.
3. Bom resgate quando o valor obtido supera o custo do milheiro do usuário. Mostre os dois números.
4. Compare sempre com LATAM Pass (`latam-pass`), Azul Fidelidade (`azul-fidelidade`), Avios (`avios`) e o dinheiro, para o grupo inteiro e incluindo o trecho doméstico.

Exemplo de 2026-12 (2 adultos e 1 criança, março de 2027, GRU para EUA ida e volta): Smiles com 74 mil na ida (Avianca) e 69 mil na volta (American) somou 429 mil milhas. Com milheiro de R$ 15 deu R$ 6.435 mais taxas, contra R$ 14.747 em dinheiro do bilhete único LATAM saindo de Ji-Paraná. Bom preço, mas exigia trecho doméstico e traslado à parte.

## Passo 5. Riscos que sempre devem ser ditos

- Bilhetes separados (doméstico em uma emissão, internacional em outra) não têm proteção de conexão. Deixe 4 a 5 h de folga ou pernoite.
- Voo de volta que chega de madrugada em hub (MAO, GRU) pede margem grande até o voo para casa.
- Nome igual ao passaporte, passaporte e visto válidos para a data da viagem.

## O que esta skill NÃO cobre

- Preço exato com taxas, que só a tela de emissão da Smiles mostra.
- Status Smiles e Clube Smiles em detalhe (valores mudam com frequência).
- Compra de milhas: só recomende se o custo do milheiro resultante for menor que o valor obtido no resgate.
