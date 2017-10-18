# Apartado 1

Generar una secuencia A n de N = 10 números aleatorios de valores ±2.

Función genérica para la generación de números aleatorios:

```matlab
N = 10;
An = 2 * sign(randn(1,N) + x_0);
```

## Solución 

```matlab
% Número de muestras que va a tener la señal
N = 10;

% Señal con valores +/- 2 con rand, randn y randi
An1 = 4 * randi([0,1], 1, N) - 2;
An2 = 2 * sign(randn(1, N));
An3 = 2 * sign(rand(1, N) - 0.5);

% Mostramos la secuencia
h = stem(An1);
set(h, 'linewidth', 2.0);
```

# Apartado 2

Generar un pulso rectangular de energía unidad s(t), representado mediante L = 8 muestras

```matlab
% Número de muestras
L = 8;

% Energía
E = 1;

% Señal discreta y normalizada
sn = ones(1, L);
sn = sqrt(E/L) * sn;
```
## Apartado 5

Relación entre la energía entre una señal continua y discreta

```matlab
gn = 1/sqrt(Tm) * gt
```


