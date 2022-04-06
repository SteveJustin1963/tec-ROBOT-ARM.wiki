
## Bit-Banging PWM 
loop io on/off with duration
``` 
:A
  #01 \>2  \\ high
  20()     \\ delay 10% duty cycle, scale d to get kHz
  #00 \>2  \\ write low
  80()    \\ delay 90% duty cycle, kHz=?
  A;

\\ :A #01 \>2 20() #00 \>2 80() A;
```
