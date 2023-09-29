| Tipo | Especificação |
| --- | --- |
| **Atoresr** | Cliente |
| **Sumário** | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda. |
| **Complexidade** | Médio |
| **Regras de Negócio** | N/D |
| **Pré-condições** | N/D |
| **Pós-Condição** | O valor inserido é adicionado ao saldo total disponível. |
| **Pontos de Inclusão** | N/D  |
| **Pontos de Exclusão** | N/D  |

**Fluxo Principal**

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. O Cliente insere uma nota de papel-moeda. | 2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes |
| | 4. O Sistema adiciona o valor ao saldo disponível. |
| | 5. O Sistema informa que a nota de papel-moeda foi aceita. |
| | 6. O sistema informa o saldo atual. Caso de Uso é encerrado |

**Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.*

| Cliente / Prestador | Sistema |
| --- | --- |
| | 1. O Sistema devolve a nota de papel-moeda. |
| | 2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida |
| 3. O Cliente retira a nota de papel-moeda. | |
| | 4. Volta ao passo 6 do Fluxo Principal |

**Fluxo Alternativo - Remoção do Cartão**

| Cliente / Prestador | Sistema |
| --- | --- |
| 2.1.1. O Cliente / Prestador seleciona um dos cartões; | 2.1.2. O sistema exibe as informações do cartão; |
| 2.1.3. O Cliente/ Prestador solicita a remoção do cartão; | 2.1.4. O sistema remove o cartão e confirma o sucesso da operação; |



