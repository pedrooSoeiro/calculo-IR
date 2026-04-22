# 💰 Calculadora de Imposto de Renda (JS)

Uma aplicação simples em JavaScript para calcular o desconto de imposto de renda e o salário líquido com base em faixas salariais.

---

## 🚀 Como Funciona
O programa solicita o salário bruto do usuário e aplica as regras de tributação baseadas nas seguintes faixas:

| Salário Bruto (R$) | Alíquota |
| :--- | :--- |
| Até 5.000,00 | Isento |
| 5.000,01 até 6.500,00 | 7,5% |
| 6.500,01 até 8.000,00 | 15% |
| 8.000,01 até 10.000,00 | 22,5% |
| Acima de 10.000,00 | 27,5% |

---

## 💻 Tecnologias Utilizadas
* **JavaScript (ES6+)**: Lógica de programação e manipulação de dados.
* **Template Strings**: Para exibição formatada do relatório.

---

## 🛠️ O Código
O diferencial deste script é a lógica de **condicionais decrescentes**, que garante que o cálculo não pare na primeira faixa atingida, mas sim na alíquota correta para o montante total.

### Exemplo de saída no Alert:
> **--- RELATÓRIO SALARIAL ---** > **Salário Bruto:** R$ 15000.00  
> **Alíquota Aplicada:** 27,5%  
> **Imposto Descontado:** R$ 4125.00  
> **Salário Líquido:** R$ 10875.00  

---

## 📝 Como executar
1. Copie o código JavaScript.
2. Cole no console do seu navegador ou em um arquivo `.js` vinculado a um HTML.
3. Insira o valor desejado quando o prompt aparecer.

---

### ✒️ Desenvolvido por:
[Seu Nome/Github]
