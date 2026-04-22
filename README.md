# FDA Lab 1 — Fondamenti di MATLAB
**Fondamenti di Automatica — Politecnico di Milano**

Appunti e codice di riferimento del primo laboratorio MATLAB,
basati sulle slide ufficiali del corso (2026).

---

## Contenuto del repository

| File | Descrizione |
|------|-------------|
| `FDA_Lab1_MATLAB_Reference.m` | Script principale: tutti i concetti con esempi e tutti gli esercizi |
| `radici2.m` | Funzione esterna (Esercizio 5) |
| `README.md` | Questo file |

---

## Argomenti coperti

### 0 — Comandi base dell'ambiente
- `clear all`, `clc`, `close all`
- `whos`, `help`, `load`, `save`, `cd`

### 1 — Variabili e operazioni scalari
- Assegnazione con `=`, soppressione output con `;`
- Operatori: `+` `-` `*` `/` `^`
- Funzioni trigonometriche in radianti: `sin` `cos` `tan` `asin` `acos` `atan`
- Funzioni in gradi: `sind` `cosd` `tand` `asind` `acosd` `atand`
- Esponenziale e logaritmi: `exp` `log` `log2` `log10`
- Altre: `sqrt` `abs` `sign` `floor` `ceil`
- Numeri complessi: `abs` `angle` `real` `imag` `conj`
- Costante `pi`

### 2 — Vettori
- Creazione manuale `[1 2 3]`, vettore colonna `[1; 2; 3]`
- Passo uniforme `start:step:end`
- `linspace(inizio, fine, n_punti)`
- Trasposizione `'`
- Indicizzazione: `v(i)`, `v(end)`, `v(2:4)`, `v(1:2:end)`

### 3 — Matrici
- Creazione: `[1 2; 3 4]` — spazio separa colonne, `;` separa righe
- Matrici speciali: `eye(n)` `zeros(m,n)` `ones(m,n)` `randi(M,n)`
- Indicizzazione riga-colonna: `A(i,j)` `A(i,:)` `A(:,j)` `A(i:h,j:k)` `A(i,end)`
- Indicizzazione lineare: `A(k)` con k che scorre per colonne
- `size(A)`, `length(A)`

### 4 — Operazioni con matrici
- Elemento per elemento: `+` `-` `.*`
- Matriciali: `*` `/` `^(-1)`
- `det(A)`, `inv(A)`, `A\b`
- `eig(A)` — autovalori e autovettori
- `expm(A)` — esponenziale di matrice e^A
- `diag(v)` / `diag(A)` — crea/estrae diagonale

### 5 — Operatori logici e condizioni
- Confronto: `>` `>=` `<` `<=` `==` `~=`
- Logici: `&` `|` `~`
- Indicizzazione booleana: `A(A > 0)`
- `mod(x, n)` — resto divisione (test parità)
- `find(condizione)` — indici degli elementi che soddisfano la condizione

### 6 — Costrutti: for / while / if
- Ciclo `for i = start:step:end ... end`
- Ciclo `while condizione ... end`
- Condizionale `if / elseif / else / end`

### 7 — Polinomi
- Rappresentazione come vettore di coefficienti (grado decrescente)
- `roots(p)` — radici
- `polyval(p, x)` — valutazione in un punto o vettore
- `conv(p1, p2)` — prodotto tra polinomi
- `polyfit(x, y, n)` — fitting polinomiale di grado n

### 8 — Funzioni
- **Function handle**: `f = @(x) sin(2*x + pi/4)`
- **Funzione esterna**: file `.m` con stesso nome della funzione
- Come documentare con `%` per `help`

### 9 — Grafici
- `figure`, `plot(x, y)`, `hold on`
- `grid on`, `box on`
- `xlabel`, `ylabel`, `title`, `legend`
- `axis([xmin xmax ymin ymax])`
- `subplot(m, n, k)`
- Stili: `'r--'`, `'ko'`, `'b-*'`, `'LineWidth'`
- `close`, `close all`

---

## Esercizi inclusi nello script

| # | Argomento | Cosa fa |
|---|-----------|---------|
| Es. 1 | Variabili scalari | Calcola x, y, z con funzioni matematiche |
| Es. 2 (pt 1-3) | Matrici | Crea a, b, C; estrae sottomatrice D; indicizzazione lineare |
| Es. 2 (pt 4-6) | Matrici avanzate | det, eig, verifica e^C = T⁻¹ e^{C_D} T |
| Es. 3 | Logica e costrutti | Matrice randi; trova pari/dispari con mod e find |
| Es. 4 | Funzioni e grafici | Fitting polinomiale su sin, confronto errori, plot |
| Es. 5 | Funzione esterna | radici2.m — formula quadratica, verifica con roots |

---

## Come usare

1. Clona il repository o scarica i file
2. Apri MATLAB e imposta la **Current Folder** sulla cartella scaricata
3. Apri `FDA_Lab1_MATLAB_Reference.m`
4. Esegui **sezione per sezione** con `Ctrl+Enter` (consigliato per imparare)  
   oppure tutto il file con `F5`

> ⚠️ `radici2.m` deve trovarsi nella **stessa cartella** dello script principale
> per poter essere chiamata dall'Esercizio 5.

---

## Note
- Corso: Fondamenti di Automatica, A.A. 2025/2026
- Docenti lab: Francesco Ferraboli, Lorenzo Desiderato
- Prossimo laboratorio: Simulink (31/03/2025)