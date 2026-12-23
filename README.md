# Análise de Simulação de Fluxo de Clientes em Barbearia

Este projeto foi desenvolvido com o software Arena para analisar o fluxo de clientes em uma barbearia com múltiplos recursos (barbeiros e profissional de unha) e avaliar seu desempenho operacional.

## 🎯 Objetivo

O objetivo foi determinar indicadores chave da operação ao longo de 8 horas, como a taxa de ocupação dos profissionais, o tamanho e tempo de espera nas filas, o tempo total de permanência do cliente e o número total de clientes atendidos.

## 🛠️ Parâmetros e Ferramentas

* **Software:** Arena
* **Tempo de Simulação:** 8 horas
* **Chegada de Clientes:** Exponencial (média 10 minutos)
* **Corte de Cabelo (3 Barbeiros):** Triangular (15, 20, 25 minutos)
* **Serviço de Unha (1 Profissional):** Realizado por 30% dos clientes, com tempo Triangular (10, 15, 20 minutos)

## 📊 Análise e Resultados Chave

* **Taxa de Ocupação:** Cada um dos 3 barbeiros esteve ocupado em média **65,54%** do tempo, enquanto a profissional de unha esteve ocupada apenas **28,13%** do tempo.
* **Filas e Espera:** As filas e os tempos de espera foram mínimos. O tempo médio na fila do corte foi de **1,46 minutos**, e na fila da unha, de **0,44 minutos**.
* **Tempo Total do Cliente:** Em média, um cliente passou **24,49 minutos** na barbearia.
* **Clientes Atendidos:** 45 clientes foram atendidos no período.

## 💡 Conclusão e Recomendações

O sistema foi considerado **bem dimensionado** para a demanda atual, sem gargalos significativos. A capacidade dos barbeiros é adequada, e a profissional de unha possui **ociosidade considerável**.

**Recomendação Principal:** Dada a baixa utilização, a gestão poderia criar estratégias para **aumentar a demanda pelo serviço de unha** (ex: promoções) ou avaliar a possibilidade de que a profissional execute outras tarefas nos períodos de ociosidade.
