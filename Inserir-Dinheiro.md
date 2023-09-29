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

| Cliente / Prestador | Sistema |
| --- | --- |
| 1. O Cliente / Prestador entra no perfil e vai para seus cartões salvos; | 2. O sistema exibe os cartões salvos; |
| 3. O Cliente / Prestador seleciona a opção de cadastrar um novo cartão; | 4. O sistema solicita as informações do cartão; |
| 5. O Cliente / Prestador entra com as informações do cartão; | 6. O sistema salva o cartão e confirma o sucesso da operação; |

**Fluxo Alternativo - Alterações no cartão**

| Cliente / Prestador | Sistema |
| --- | --- |
| 2.1. O Cliente / Prestador seleciona um dos cartões; | 2.2. O sistema exibe as informações do cartão; |
| 2.3. O Cliente / Prestador solicita alterar as informações do cartão; | 2.4. O sistema solicita as novas informações; |
| 2.5. O Cliente / Prestador entra com as novas informações; | 2.6. O sistema salva as novas informações e confirma o sucesso da operação; |

**Fluxo Alternativo - Remoção do Cartão**

| Cliente / Prestador | Sistema |
| --- | --- |
| 2.1.1. O Cliente / Prestador seleciona um dos cartões; | 2.1.2. O sistema exibe as informações do cartão; |
| 2.1.3. O Cliente/ Prestador solicita a remoção do cartão; | 2.1.4. O sistema remove o cartão e confirma o sucesso da operação; |



