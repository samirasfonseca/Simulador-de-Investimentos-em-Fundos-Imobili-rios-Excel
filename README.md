# 📊 Simulador de Investimentos em Fundos Imobiliários (Excel)

![Excel](https://img.shields.io/badge/Excel-Financeiro-green)
![Status](https://img.shields.io/badge/Status-Concluído-success)
![DIO](https://img.shields.io/badge/Desafio-DIO-blue)
![GitHub](https://img.shields.io/badge/GitHub-Documentação-black)

Este projeto foi desenvolvido como parte de um **desafio prático da plataforma DIO**, com o objetivo de aplicar conceitos de **Excel** na criação de uma ferramenta funcional para **simulação de investimentos em Fundos Imobiliários (FIIs)**.

A planilha permite simular diferentes cenários de investimento, auxiliando na **tomada de decisões financeiras mais informadas**, por meio da automatização de cálculos como patrimônio acumulado e dividendos mensais.

---

## 🎯 Objetivo do Projeto

Criar uma ferramenta em **Excel** capaz de:

- Simular investimentos mensais em Fundos Imobiliários  
- Calcular automaticamente o valor total investido  
- Estimar o patrimônio acumulado ao longo do tempo  
- Calcular os dividendos mensais com base na taxa de rendimento  
- Evitar erros comuns de preenchimento por meio de validação de dados  

---

## 🧠 Conceitos Abordados

- 📌 Fundamentos de Fundos Imobiliários (FIIs)  
- 📈 Juros compostos com aportes mensais  
- 💸 Cálculo de dividendos mensais  
- 🧮 Funções financeiras do Excel (`VF`)  
- 🔒 Validação de dados no Excel  
- 📊 Visualização de dados com gráficos  
- 🗂️ Documentação técnica com Markdown  
- 🌐 Uso do GitHub para versionamento e compartilhamento  

---

## 🛠️ Funcionalidades da Planilha

### 🔹 Entrada de Dados
O usuário pode informar:
- Valor do investimento mensal  
- Período de investimento (em meses)  
- Taxa de rendimento mensal (%)  

### 🔹 Resultados Automáticos
A planilha calcula automaticamente:
- 💰 Valor total investido  
- 📈 Patrimônio acumulado  
- 💸 Dividendos mensais estimados  

### 🔹 Validação de Dados
- Taxa de rendimento limitada entre **0% e 5% ao mês**
- Período de investimento não permite valores negativos
- Evita simulações irreais ou erros de digitação

### 🔹 Gráfico Automático
- Gráfico de linha mostrando a **evolução do patrimônio ao longo do tempo**
- Atualização automática conforme os dados inseridos

---

## 📂 Estrutura do Repositório

📁 simulador-fundos-imobiliarios-excel <br>
┣ 📄 README.md<br>
┣ 📊 Simulador_Investimentos_Fundos_Imobiliarios.xlsx<br>
┗ 📁 images<br>
┣ 🖼️ entrada-dados.png<br>
┣ 🖼️ resultados.png<br>
┗ 🖼️ grafico-patrimonio.png<br>

---


---

## 🧪 Exemplo de Simulação

**Entradas:**
- Investimento mensal: R$ 500  
- Período: 24 meses  
- Taxa de rendimento mensal: 0,8%  

**Resultados:**
- 💰 Total investido: R$ 12.000  
- 📈 Patrimônio acumulado: R$ 13.276,95  
- 💸 Dividendos mensais estimados: R$ 106,22  

---

## 📊 Fórmulas Utilizadas

### 🔹 Valor Total Investido
excel
=Investimento_Mensal * Período

##🔹 Patrimônio Acumulado

=VF(taxa; períodos; -aporte; 0; 1)

##🔹 Dividendos Mensais

=Patrimônio_Acumulado * taxa

***A função VF foi utilizada para garantir maior precisão no cálculo de aportes mensais com juros compostos.***

##🚀 Aprendizados com o Projeto

🔹Com este desafio, foi possível:

🔹Aplicar o Excel como ferramenta de análise financeira

🔹Compreender melhor o funcionamento de investimentos em FIIs

🔹Automatizar cálculos financeiros complexos

🔹Utilizar validações para evitar erros comuns

🔹Documentar um projeto técnico de forma clara e profissional

🔹Utilizar o GitHub como portfólio de projetos

##🔗 Recursos Utilizados

🔹Plataforma DIO

🔹Microsoft Excel

🔹GitHub

🔹Markdown

##👩‍💻 Autora

Samira Santos da Fonseca
Projeto desenvolvido para fins educacionais como parte de um desafio prático da DIO.
