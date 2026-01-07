# Projeto | Análise de Criminalidade - Região do ABC (2025)

## 1\. Objetivo do Projeto

Este projeto consiste na extração e análise da base de dados da Secretária de Segurança Pública do Estado de São Paulo na região do ABC Paulista. O objetivo é transformar dados brutos de ocorrências criminais através da visualização de dados.

O objetivo principal é mapear e monitorar os padrões de criminalidade na região para identificar possíveis tendências e pontos de atenção. O projeto foi estruturado para:

* **Garantir a integridade dos dados:** Implementação de versionamento de arquivos brutos (Raw Data) para segurança e histórico.
* **Automatizar o tratamento:** Processo de ETL (Extract, Transform, Load) em Python para limpeza, tipagem e padronização dos dados da Secretaria de Segurança Pública.
* **Visualização Estratégica:** Criação de um Dashboard interativo no Power BI para facilitar a leitura de métricas no dataset como um todo

## 2\. Análise dos Principais Insights:

* **Estatísticas Gerais:** Ao todo, tivemos 54.750 ocorrências de crimes e uma média diária de 180,10 crimes. Além disso, o mês com a maior variação % mensal foi em Julho de 2025, com um aumento de 8,04%, comparado a junho do mesmo ano, com uma diminuição de 11,14% de incidência criminal;
* **Maior Ocorrência Criminal por Município:** Dentre os 7 municípios da região, Santo André lidera entre os municípios com maior incidência criminal (18.923) e Rio Grande da Serra como um dos menores da região (592);
* **Tipo de Natureza Criminal:** Dentre os tipos, furto (21.808) e Roubo (10.957) configuram-se como um dos tipos de crimes que mais ocorrem;
* **Ocorrência Criminal Mensal:** Dentre os meses disponíveis (janeiro a outubro de 2025), janeiro se configura como um dos maiores meses de ocorrência (5.890) e junho como um dos menores (5.090);
* **Pico de Horário por Incidência Criminal:** Entre a faixa de horário que compreende desde às 00h até às 23:59, sendo que os horários que tem um maior pico de ocorrência se dá das 17h até às 20h. Por outro lado, o período menos movimentado se encontra das 00h até às 8h.

## 3. Ferramentas e Bibliotecas Usadas:
* **Linguagem:** Python 3
* **Biblioteca:** Pandas (manipulação de dados)
* **Ambiente:** Jupyter Notebook
* **Template do Dashboard**: Figma (Visual do dashboard)
* **Dashboard**: Power BI (visualização de dados)
