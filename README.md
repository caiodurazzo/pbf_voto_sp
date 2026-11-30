# População pobre, eleitorado “vermelho”? Aplicando técnicas de análise geoespacial em São Paulo

Este projeto investiga se a cobertura do Programa Bolsa Família (PBF) e a votação em Lula no segundo turno da eleição presidencial de 2026 se associam territorialmente nos 96 distritos do município de São Paulo. Utilizando o I de Moran bivariado e o indicador local de associação espacial (LISA), a análise identifica onde alta cobertura do PBF coincide com alta votação lulista na vizinhança, onde ocorre o inverso e onde o padrão se rompe. O trabalho tem caráter exploratório e descreve territórios, não comportamento individual de eleitores.

## Resultados e interpretação

![Clusters do LISA bivariado por distrito de São Paulo](graficos/mapa_lisa_bv_pbf_lula.png)

**Há associação espacial positiva e significativa.** Ambas as variáveis são fortemente agrupadas no espaço, indicando que distritos com maior cobertura do PBF tendem a ser cercados por vizinhos com maior votação em Lula.

- **Alto PBF – vizinhança Alto Lula (vermelho).** 
Concentram-se no extremo sul (Jardim Ângela, Parelheiros, Capão Redondo, Cidade Dutra, Grajaú) e na zona leste (Cidade Tiradentes, Guaianases, Lajeado, Iguatemi, José Bonifácio). É o núcleo mais consistente da associação positiva: periferias com alta cobertura do PBF, cercadas por votação lulista elevada.

- **Baixo PBF – vizinhança Baixo Lula (azul-escuro).** 
Formam blocos no centro-leste (Tatuapé, Água Rasa, Vila Formosa, Carrão, Vila Prudente) e no setor sudoeste (Moema, Itaim Bibi, Campo Belo, Saúde). É o espelho do cluster anterior: baixa cobertura do PBF e votação lulista menor.

- **Baixo PBF – vizinhança Alto Lula (azul-claro).** 
Liberdade, Bela Vista, Consolação e Santa Cecília, no centro. São distritos com baixo PBF cercados por votação lulista alta, um padrão que a relação "mais PBF, mais Lula" não explica. Podendo estar ancorado no antibolsonarismo ou efeitos indiretos do PBF.

- **Alto PBF – vizinhança Baixo Lula (laranja).** 
Belém, Vila Maria, Vila Medeiros, Pari e Sapopemba. Têm cobertura relativamente alta do PBF, mas vizinhança com votação lulista menor, que possui menor presença do PBF.