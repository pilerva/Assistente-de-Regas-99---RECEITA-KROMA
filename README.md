[README (1).md](https://github.com/user-attachments/files/35814481/README.1.md)
# Assistente de Regas — RECEITA KROMA

Calculadora e diário de cultivo para quem faz **cropsteering** em cultivo indoor com a **receita KROMA**, a **Athena Pro convertida**, o **EasyCoco**, o **King Solomon Convertida** ou o **Advanced Nutrients Convertida**. É uma página única, em português, que funciona direto no navegador, inclusive no celular.

## O que ele faz

- **Cronograma de irrigação (P0–P3):** calcula o horário e o volume de cada disparo conforme o estágio do cultivo (vegetativo, stretch, bulk, maturação), o tamanho do vaso e o EC desejado.
- **Metas de runoff** em porcentagem e em mL, com o runoff esperado de cada rega no gráfico.
- **Cinco receitas:** KROMA, Athena Pro convertida, EasyCoco (Partes A, B e C), King Solomon Convertida e Advanced Nutrients Convertida (pH Perfect), ambos convertidos para os mesmos sais. Cada receita mostra as gramas por litro e o EC de cada fase, e o King Solomon usa as doses da tabela do fabricante dentro das fases de sempre (Stretch semanas 1-3, Bulking semanas 4-7 e Maturação semanas 8-9). A Rega do diário também aceita as cinco, ou um nome digitado por você.
- **Receita em pó:** gramas de cada sal para o seu tanque, na ordem certa de dissolução.
- **Frascos concentrados:** quanto usar de cada frasco por litro e por tanque, com pote de 100 mL, 250 mL, 500 mL ou 1 litro.
- **Calendário do cultivo:** registre Rega, Foliar, Poda, Treinamento, Colheita e Cura por dia, com EC de entrada e saída, pH, runoff, peso e anotações.
- **Fases do cultivo:** informe as datas de Vega e Flora e veja os dias de cada fase. O canto do calendário mostra Vega, Flora, Secagem ou Cura conforme o dia.
- **Várias plantas**, cada uma com o próprio calendário. Você pode **arquivar** as que já terminaram e **restaurar** quando quiser, sem perder nenhum dado.
- **Gráfico de EC e runoff** ao longo dos dias.
- **Resumo da planta:** linha do tempo das fases, alertas de EC e runoff, receita atual, indicadores de colheita e secagem e comparação entre plantas.
- **Backup:** exporte e importe todos os seus dados.
- Tema claro e escuro.

## Como usar

Abra o link da página no navegador. Não precisa instalar nem criar conta.

Para usar sem internet, baixe o arquivo `index.html` e abra no navegador.

## Sais usados

| Sal | Produto de referência | Garantia |
|---|---|---|
| Nitrato de cálcio | Haifa Cal Prime | 17% N, 33% CaO (23,5% Ca) |
| Cálcio sem nitrogênio (só na Maturação da KROMA) | Haifa Cal Absolute | 30,1% Ca, 42,2% CaO, 0% N |
| Nitrato de potássio | Haifa | 13% N, 2% P₂O₅, 44% K₂O |
| Sulfato de magnésio | Multi marcas | 9% Mg, 12% S |
| MKP (fosfato monopotássico) | Haifa | 51,5% P₂O₅, 34% K₂O |
| Sulfato de potássio | Yara Tera | 50% K₂O, 17,5% S |
| Micronutrientes | Micromix (Rigrantec) | 4% N, Fe 7,5%, Mn 3,4%, B 0,7%, Zn 0,6%, Cu 0,3%, Mo 0,1% |

## Aviso importante

Esta é uma ferramenta de apoio, não uma recomendação técnica. Os valores são uma referência de partida:

- A conversão da **Athena Pro** é uma aproximação feita com os sais disponíveis:
  - **Macronutrientes:** 95–98% de fidelidade (o menor valor é no vegetativo).
  - **Micronutrientes:** cerca de 55%. Como o Micromix é um produto único, não dá para acertar todos ao mesmo tempo. Ferro, zinco, boro e cobre ficam 20–25% fora (74–79% de fidelidade), o manganês fica mais que o dobro e o molibdênio fica bem abaixo. Os números foram calculados na fase de **Bulk** (EC 2,4), e nas outras fases o resultado é parecido.
  - Os micros da Athena vêm de garantias de rótulo arredondadas, então esses percentuais são estimativas.
- A conversão do **King Solomon** também é uma aproximação feita com os sais disponíveis:
  - **Macronutrientes:** cerca de 89% de fidelidade. O nitrogênio, o fósforo e o potássio vêm do rótulo. O enxofre é o mais distante (80–83%).
  - **Micronutrientes:** cerca de 35%. O ferro chega perto (88–95%), o manganês fica em cerca de 40%, o boro e o cobre em 22–27%, o molibdênio em cerca de 19% e o zinco abaixo de 10%. Como o Micromix é um produto único, não dá para acertar todos ao mesmo tempo.
  - Cálcio, magnésio, enxofre e micros foram estimados pelas faixas da ficha de segurança do fabricante, que não informa o teor exato, então esses percentuais são estimativas e os micros são pouco confiáveis.
- A conversão do **Advanced Nutrients pH Perfect** é a menos precisa das quatro:
  - **Macronutrientes:** cerca de 80%. Nitrogênio, fósforo, potássio e cálcio ficam em 97–99%, e o magnésio em cerca de 90%. O enxofre fica bem acima do alvo (cerca de 3,5 vezes), porque o magnésio da fórmula original vem como nitrato de magnésio, e com sulfato de magnésio o enxofre acompanha.
  - **Micronutrientes:** não foram convertidos. A ficha só dá o limite máximo de cada micro e não lista o ferro, então o Micromix foi mantido em uma dose fixa (0,015 g/L por mL/L de cada parte, ou 0,06 g/L na dose de 4 mL/L).
  - A ficha de segurança só informa faixas de concentração e deixa parte da fórmula como segredo industrial, então os valores de cálcio, magnésio e enxofre são estimativas.
- Sempre confirme o EC e o pH da solução com o seu **medidor** e ajuste ao seu cultivo, à sua água e aos seus sais.

## Privacidade

- O app **não envia nada para a internet**. Não há anúncios, cadastro, rastreamento nem servidor.
- Tudo o que você registra fica **salvo só no navegador do seu aparelho**. Ninguém mais vê.
- Por isso, **faça backup de vez em quando** (menu ⋯ → Exportar). Se você limpar os dados do navegador ou trocar de aparelho, só o arquivo de backup traz seus registros de volta (menu ⋯ → Importar).
- O código está todo no arquivo `index.html`. Você pode abrir e ler antes de usar.

## Fontes

- **Receita KROMA:** doses e estratégia de irrigação fornecidas pelo autor do app.
- **King Solomon:** tabela de alimentação do fabricante (Feed Chart, em g/galão, convertida para g/L), rótulos dos produtos e fichas de segurança (SDS) em [ksolomonag.com](https://ksolomonag.com).
- **Advanced Nutrients:** fichas de segurança (SDS) do pH Perfect Grow, Micro e Bloom (composição e densidade) e a tabela de doses do fabricante em [advancednutrients.com](https://www.advancednutrients.com).
- **EasyCoco:** tabela de alimentação e observações do fabricante ([easycoco.com.br](https://www.easycoco.com.br)).
- **Athena Pro:** tabela de alimentação da própria Athena (linhas Core, Grow e Bloom, regimes Normal e Heavy), usada como alvo da conversão.
- **Garantias dos sais:** rótulos dos produtos usados pelo autor. O nitrato de cálcio Haifa Cal Prime (17% N, 23,5% Ca) também foi conferido na [Custom Hydro Nutrients](https://customhydronutrients.com/collections/haifa-cal-prime-17-0-0-with-23-5-calcium).
- **Micromix (Rigrantec):** garantia de rótulo do fabricante.
- **Cálculos de EC, concentração dos frascos e fidelidade da Athena:** feitos para este app a partir dos dados acima.
