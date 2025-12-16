## Lab 1 - helloWorld
**Criteria:**  Demo the LEDs in your RGB LED lighting up one at a time, R -> G -> B at a 250ms on 250ms off rate for each LED. Use pins PB15, PB14, and PB13 for this. Submit your commented code for main.c for Part 3.

### &nbsp;

[Lab Document](https://github.com/user-attachments/files/24199293/ECET260.-.Lab1.-.helloWorld.2.pdf)

### &nbsp;

```c
#include "main.h"

int main(void) {
    HAL_Init();
    while (1) {
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
        HAL_Delay(500);
    }
}
```
fin 