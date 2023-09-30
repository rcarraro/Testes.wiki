| Tipo | Especificação |
| --- | --- |
| **Identificador** | CSU03 |
| **Nome** | Solicitar troco |
| **Atores** | Cliente |
| **Sumário** | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
| **Complexidade** | Fácil |
| **Regras de Negócio** | N/D |
| **Pré-condições** | O saldo que o cliente inseriu na máquina é acima do valor do bilhete |
| **Pós-Condição** | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. |
| **Pontos de Inclusão** | N/D  |
| **Pontos de Exclusão** | N/D  |

**Fluxo Principal**

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. O Cliente solicita devolução do saldo restante como troco | --- |
| | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda. |
| | 3. O Sistema zera o valor do saldo |
| | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda. |

**Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete**

| Ações do Ator | Ações do Sistema |
| --- | --- |
| | 1. O Sistema informa que o saldo é insuficiente. |
| | 2. Volta ao passo 3 do Fluxo Principal |