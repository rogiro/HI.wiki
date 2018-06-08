## Message types

### Generic messages

| Message | Code  |
| --------| :---: |
| OK      |  4    |
| NOK     |  5    |
| Ready   |  6    |
| Error   |  9    |


### SAMP specific messages

| Message      | Code  |
| -------------| :---: |
| HELLO        |  101  |
| RESET        |  102  |
| GET REG ID   |  103  |
| SET REG ID   |  104  |
| GET MODEL    |  105  |
| SET MODEL    |  106  |
| GET DEVICE   |  107  |
| SET DEVICE   |  108  |
| KEEP ALIVE   |  109  |


### Registration Unit messages

| Message      | Code  |
| -------------| :---: |
| Register DCU |  91   |
| Set DCU      |  92   |
| Shtudown     |  99   |


### CCU messages

| Message        | Code  |
| ---------------| :---: |
| Register MCU   |  21   |
| Device Details |  22   |


## Error subtypes

| Type             | Code  |
| -----------------| :---: |
| CRC Error        |  4    |
| Overflow         |  5    |
| Unexpected input |  6    |
| Invalid Message  |  7    |
| Timeout          |  8    |

