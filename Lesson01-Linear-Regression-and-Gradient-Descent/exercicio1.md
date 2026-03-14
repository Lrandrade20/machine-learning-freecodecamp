## Problem Statement

This tutorial takes a practical and coding-focused. We'll define the terms _machine learning_ and _linear regression_ in the context of a problem, and later generalize their definitions. We'll work through a typical machine learning problem step-by-step:


> **QUESTION**: ACME Insurance Inc. offers affordable health insurance to thousands of customer all over the United States. As the lead data scientist at ACME, **you're tasked with creating an automated system to estimate the annual medical expenditure for new customers**, using information such as their age, sex, BMI, children, smoking habits and region of residence. 
>
> Estimates from your system will be used to determine the annual insurance premium (amount paid every month) offered to the customer. Due to regulatory requirements, you must be able to explain why your system outputs a certain prediction.
> 
> You're given a [CSV file](https://raw.githubusercontent.com/JovianML/opendatasets/master/data/medical-charges.csv) containing verified historical data, consisting of the aforementioned information and the actual medical charges incurred by over 1300 customers. 
> <img src="https://i.imgur.com/87Uw0aG.png" width="480">
>
> Dataset source: https://github.com/stedy/Machine-Learning-with-R-datasets


**EXERCISE**: Before proceeding further, take a moment to think about how can approach this problem. List five or more ideas that come to your mind below:
 
 1. Conforme as pessoas vão ficando mais velhas, mais riscos de saúde aumentam
 2. O Sexo determina alguns cuidados específicos para com o individuo de tal sexo(ex: Mulher pode ter cancer de mama, homem pode ter cancer de prostata) 
 3. O BMI (IMC) é um fator de alerta para análise de doenças relacionadas ao Peso.
 4. Uma pessoa que fuma aumenta bastante as chances de doenças que o tabagismo pode ocasionar.
 5. A localidade podem dar uma noção do estado financeiro da pessoa.
