%% ============================================================
%  FDA_Lab1_MATLAB_Reference.m
%  Fondamenti di Automatica - Laboratorio 1
%  Politecnico di Milano
%
%  Riassunto completo di tutti i concetti e comandi del Lab 1:
%    1. Comandi base dell'ambiente
%    2. Variabili e operazioni scalari
%    3. Vettori e matrici (creazione, indicizzazione, operazioni)
%    4. Condizioni logiche e costrutti (for, while, if)
%    5. Polinomi
%    6. Funzioni (handle e file esterno)
%    7. Grafici e visualizzazione
%    8. Esercizi completi (1-5)
%
%  Uso: esegui sezione per sezione con Ctrl+Enter (Run Section)
%       oppure tutto insieme con F5 (Run)
% ============================================================

%% ============================================================
%  SEZIONE 0 — COMANDI BASE DELL'AMBIENTE
% ============================================================
% Prima di iniziare è buona pratica pulire workspace e command window.

clear all    % cancella TUTTE le variabili dal workspace
clc          % pulisce la command window (non cancella variabili)
close all    % chiude tutte le finestre grafiche aperte

% Altri comandi utili:
%   clear x          -> cancella solo la variabile x
%   whos             -> elenca tutte le variabili (nome, size, tipo, bytes)
%   help <funzione>  -> mostra la documentazione della funzione
%   load 'file.mat'  -> carica variabili da un file .mat
%   save 'file.mat'  -> salva le variabili in un file .mat
%   cd               -> mostra/cambia la directory di lavoro corrente

% Esempio:
whos   % workspace vuoto all'inizio


%% ============================================================
%  SEZIONE 1 — VARIABILI E OPERAZIONI SCALARI
% ============================================================

% --- Assegnazione variabili ---
% Il ";" finale SOPPRIME l'output nella command window.
% Senza ";", MATLAB stampa il risultato automaticamente.

a = 1.2        % stampa: a = 1.2000
b = 3.5;       % silenziato: nessun output

% --- Operatori aritmetici di base ---
somma   = a + b;   % addizione
diff    = a - b;   % sottrazione
prod    = a * b;   % moltiplicazione
div     = a / b;   % divisione
pot     = a ^ 2;   % elevamento a potenza (a^2 = a²)

% --- Funzioni matematiche ---
% ATTENZIONE: sin, cos, tan, asin, acos, atan lavorano in RADIANTI!
r1 = sin(pi/4);      % sin(π/4) = √2/2
r2 = cos(pi);        % cos(π)   = -1
r3 = asin(1);        % arcsin(1) = π/2
r4 = atan(1);        % arctan(1) = π/4
r5 = sind(45);       % sin in GRADI: sind(45°) = √2/2
r6 = cosd(180);      % cos in GRADI: cosd(180°) = -1

% Esponenziale e logaritmi
r7  = exp(1);        % e^1 = e ≈ 2.7183
r8  = log(exp(1));   % logaritmo naturale ln(e) = 1
r9  = log2(8);       % logaritmo base 2: log2(8) = 3
r10 = log10(100);    % logaritmo base 10: log10(100) = 2

% Altre funzioni utili
r11 = sqrt(9);       % radice quadrata: √9 = 3
r12 = abs(-5);       % valore assoluto: |-5| = 5
r13 = sign(-3);      % segno: -1
r14 = floor(3.7);    % arrotondamento per difetto: 3
r15 = ceil(3.2);     % arrotondamento per eccesso: 4

% Numeri complessi
z = 3 + 4i;
r16 = abs(z);        % modulo: |z| = 5
r17 = angle(z);      % argomento (in radianti)
r18 = real(z);       % parte reale: 3
r19 = imag(z);       % parte immaginaria: 4
r20 = conj(z);       % coniugato: 3 - 4i

% Costante pi greco
disp(pi)             % π ≈ 3.14159...


%% ============================================================
%  SEZIONE 2 — VETTORI
% ============================================================

% --- Creazione manuale ---
% Elementi separati da spazio o virgola → vettore RIGA
v1 = [1 2 3 4];       % vettore riga con spazi
v2 = [1, 2, 3, 4];    % vettore riga con virgole (equivalente)

% Elementi separati da ";" → vettore COLONNA
v3 = [1; 2; 3; 4];    % vettore colonna

% Trasposizione: da riga a colonna e viceversa
v4 = v1';             % ' esegue la trasposizione

% --- Vettore con passo uniforme (start:step:end) ---
% Sintassi: inizio : passo : fine
v5 = 0:2:8;           % [0 2 4 6 8]   (da 0 a 8, passo 2)
v6 = 1:5;             % [1 2 3 4 5]   (passo di default = 1)
v7 = 10:-1:6;         % [10 9 8 7 6]  (passo negativo)

% --- linspace: numero di punti fisso ---
% Sintassi: linspace(inizio, fine, numero_punti)
v8 = linspace(0, 1, 5);   % [0  0.25  0.5  0.75  1] (5 punti tra 0 e 1)

% --- Indicizzazione vettore ---
% NOTA: in MATLAB gli indici partono da 1, non da 0!
x = [10 20 30 40 50];
x(1)          % primo elemento: 10
x(3)          % terzo elemento: 30
x(end)        % ultimo elemento: 50
x(2:4)        % elementi dal 2° al 4°: [20 30 40]
x(1:2:end)    % elementi in posizione dispari: [10 30 50]
x(end-1)      % penultimo elemento: 40


%% ============================================================
%  SEZIONE 3 — MATRICI
% ============================================================

% --- Creazione manuale ---
% Elementi sulla stessa riga: separati da spazio o virgola
% Righe diverse: separate da ";" oppure andando a capo
A = [1 2 5; 3 1 4; 2 0 1];   % matrice 3x3 su una riga

% Stesso risultato, più leggibile:
B = [1 2 5;
     3 1 4;
     2 0 1];

% --- Matrici speciali ---
I3  = eye(3);          % matrice identità 3x3
Z23 = zeros(2, 3);     % matrice nulla 2x3
O33 = zeros(3);        % matrice nulla 3x3 (forma quadrata)
U23 = ones(2, 3);      % matrice di uni 2x3
R   = randi(25, 5);    % matrice 5x5 di interi casuali tra 1 e 25

% --- Indicizzazione riga-colonna: A(i, j) ---
A(2, 3)        % elemento riga 2, colonna 3 → 4
A(1, :)        % tutta la riga 1      → [1 2 5]
A(:, 2)        % tutta la colonna 2   → [2; 1; 0]
A(2:3, 2:3)    % sottomatrice righe 2-3, colonne 2-3
A(1, end)      % ultimo elemento della riga 1 → 5
A(1, 1:2:end)  % elementi in posizione dispari della riga 1

% --- Indicizzazione lineare ---
% Numera gli elementi da 1 a m*n, partendo dall'angolo in
% alto a sinistra e procedendo PER COLONNE.
%
% Per una matrice 3x3:
%   1  4  7
%   2  5  8
%   3  6  9
%
% Equivalenza: A(i,j) = A((j-1)*m + i)  dove m = n° righe
A(5)     % elemento con indice lineare 5 → A(2,2) = 1
A(10)    % elemento con indice lineare 10 → A(1,3) = 5  [=(3-1)*3+1]

% VERIFICA:
% A(2,3) == A((3-1)*3+2) == A(8)  → TRUE
A(2,3) == A(8)   % ans = 1 (true)


%% ============================================================
%  SEZIONE 4 — OPERAZIONI CON MATRICI
% ============================================================

A = [1 2; 3 4];
B = [5 6; 7 8];

% --- Operazioni elemento per elemento ---
C1 = A + B;       % somma
C2 = A - B;       % sottrazione
C3 = A .* B;      % prodotto ELEMENTO PER ELEMENTO (NON matriciale)
                  % C3(i,j) = A(i,j) * B(i,j)

% --- Operazioni matriciali ---
C4 = A * B;       % prodotto matriciale righe x colonne
C5 = A / B;       % A * inv(B)  (moltiplicazione per l'inversa a destra)
C6 = A * 3;       % moltiplicazione per scalare (= 3A)

% --- Esponenziale di matrice ---
% ATTENZIONE: exp(A) applica l'esponenziale elemento per elemento
%             expm(A) calcola l'esponenziale di matrice e^A (diverso!)
E1 = exp(A);      % [e^1 e^2; e^3 e^4]   → elemento per elemento
E2 = expm(A);     % e^A nel senso matriciale (usato in sistemi dinamici)

% --- Operazioni avanzate ---
d   = det(A);                    % determinante di A
Ai  = inv(A);                    % inversa di A (equivalente a A^(-1))
Ai2 = A^(-1);                    % inversa con elevamento a potenza

% Autovalori e autovettori
[V, D] = eig(A);
% V: colonne = autovettori di A
% D: matrice diagonale con autovalori sulla diagonale

% Matrice diagonale da vettore
Ad = diag([1 2 3]);   % crea matrice diagonale 3x3 con [1,2,3] sulla diag.

% Estrazione della diagonale da una matrice
dv = diag(A);         % restituisce il vettore della diagonale di A

% Risoluzione sistema lineare Ax = b
b_vec = [1; 2];
x_sol = A \ b_vec;    % PREFERIBILE a inv(A)*b per accuratezza numerica

% Dimensione di una matrice
[m, n] = size(A);     % m = righe, n = colonne
sz = size(A);         % vettore [m n]
len = length(A);      % max(m,n) — utile per vettori


%% ============================================================
%  SEZIONE 5 — OPERATORI LOGICI E CONDIZIONI
% ============================================================

a = 5; b = 3;

% --- Operatori di confronto ---
a > b        % maggiore          → 1 (true)
a >= b       % maggiore o uguale → 1
a < b        % minore            → 0 (false)
a <= b       % minore o uguale   → 0
a == b       % uguale            → 0  (NOTA: == non =)
a ~= b       % diverso           → 1

% --- Operatori logici ---
(a>0) & (b>0)    % AND: entrambi veri?    → 1
(a>0) | (b>10)   % OR:  almeno uno vero?  → 1
~(a>0)           % NOT: nega la condizione → 0

% In molte operazioni MATLAB usa 0 e 1 come false e true:
% if(a) è equivalente a if(a == 1)

% --- Condizioni su matrici (indicizzazione logica) ---
M = [1 -2 6 -7; 0 7 -3 2];

M_bool  = M > 0;       % matrice booleana: 1 dove M>0, 0 altrove
M_pos   = M(M > 0);    % estrae gli elementi positivi come vettore colonna
M_neg   = M(M <= 0);   % estrae gli elementi negativi (e zero)

% --- mod: resto della divisione (utile per parità) ---
mod(7, 2)    % = 1  (7 è dispari)
mod(8, 2)    % = 0  (8 è pari)

% Estrarre elementi pari da un vettore:
v = [1 2 3 4 5 6 7 8];
v_pari   = v(mod(v, 2) == 0);   % [2 4 6 8]
v_dispari = v(mod(v, 2) ~= 0);  % [1 3 5 7]

% --- find: restituisce gli indici (lineari) degli elementi che
%          soddisfano una condizione ---
idx_pari    = find(mod(v, 2) == 0);   % indici degli elementi pari
idx_dispari = find(mod(v, 2) ~= 0);   % indici degli elementi dispari


%% ============================================================
%  SEZIONE 6 — COSTRUTTI: FOR, WHILE, IF
% ============================================================

% --- Ciclo FOR ---
% Esegue il corpo per ogni valore dell'intervallo specificato
risultato_for = zeros(1, 5);   % preallocazione (buona pratica!)
for i = 1:5
    risultato_for(i) = i^2;
end
disp(risultato_for)   % [1 4 9 16 25]

% FOR con passo personalizzato:
for k = 0:2:10
    % k assume i valori 0, 2, 4, 6, 8, 10
end

% --- Ciclo WHILE ---
% Esegue il corpo finché la condizione è vera
count = 1;
risultato_while = 0;
while count <= 5
    risultato_while = risultato_while + count;
    count = count + 1;
end
disp(risultato_while)   % 15  (= 1+2+3+4+5)

% --- Costrutto IF / ELSEIF / ELSE ---
N = 10;
s = sum(1:5);   % s = 15

if s > N
    disp('s > N');
elseif s == N
    disp('s = N');
else
    disp('s < N');
end
% Stampa: 's > N' (poiché 15 > 10)

% Esempio con AND:
x_val = 3;
if (x_val > 0) & (x_val < 10)
    disp('x è compreso tra 0 e 10')
end


%% ============================================================
%  SEZIONE 7 — POLINOMI
% ============================================================
% In MATLAB un polinomio è rappresentato come vettore di coefficienti
% in ORDINE DECRESCENTE di grado.
%
% p(x) = a_n * x^n + ... + a_1 * x + a_0
%      → vettore: [a_n, a_{n-1}, ..., a_1, a_0]
%
% Esempio: p(x) = 2x^3 - x^2 + 0x + 5  → [2 -1 0 5]

p = [1 2 -3];    % p(x) = x^2 + 2x - 3

% --- Radici del polinomio ---
r = roots(p);    % risolve x^2 + 2x - 3 = 0  → r = [1; -3]
disp(r)

% --- Valutare il polinomio in uno o più punti ---
polyval(p, 0)         % p(0) = -3
polyval(p, 2)         % p(2) = 4+4-3 = 5
polyval(p, [0 1 2])   % valutazione vettorializzata

% --- Prodotto tra polinomi ---
p1 = [1 1];    % (x + 1)
p2 = [1 -1];   % (x - 1)
p_prod = conv(p1, p2);   % (x+1)(x-1) = x^2 - 1  → [1 0 -1]
disp(p_prod)

% --- Fitting polinomiale (regressione) ---
% Trova il polinomio di grado n che meglio approssima i punti (x,y)
x_fit = linspace(0, pi, 30);
y_fit = sin(x_fit);
p_fit2 = polyfit(x_fit, y_fit, 2);   % polinomio di grado 2
p_fit4 = polyfit(x_fit, y_fit, 4);   % polinomio di grado 4

% Verifica l'approssimazione calcolando l'errore quadratico:
y_approx = polyval(p_fit2, x_fit);
errore   = sum((y_fit - y_approx).^2);
disp(errore)


%% ============================================================
%  SEZIONE 8 — FUNZIONI
% ============================================================

% --- Function Handle (funzioni inline, semplici) ---
% Sintassi: f = @(variabili) espressione
% L'ordine delle variabili in @(...) è quello usato nella chiamata.

f  = @(x) sin(2*x + pi/4);       % funzione di una variabile
f2 = @(x, y) sin(x) + 2*sin(y);  % funzione di due variabili

% Valutazione:
f(pi/4)           % sin(π/2 + π/4) = sin(3π/4) = √2/2
f2(pi/2, pi/6)    % sin(π/2) + 2*sin(π/6) = 1 + 1 = 2

% Valutazione su vettore (automaticamente vettorializzata):
x_vec = linspace(0, 2*pi, 100);
y_vec = f(x_vec);   % calcola f per tutti i 100 punti

% --- Funzione esterna (file .m separato) ---
% Per funzioni più complesse, si crea un file "nome_funzione.m"
% nella Current Folder con questa struttura:
%
%   function [uscita1, uscita2] = mia_funzione(ingresso1, ingresso2)
%   % MIA_FUNZIONE  Descrizione breve (mostrata da "help mia_funzione")
%   %
%   % Descrizione dettagliata degli input e output.
%   %   ingresso1 - primo parametro
%   %   uscita1   - somma degli ingressi
%
%       uscita1 = ingresso1 + ingresso2;
%       uscita2 = ingresso1 - ingresso2;
%   end
%
% REGOLA FONDAMENTALE: il nome del file DEVE essere uguale al nome
% della funzione. Es: mia_funzione.m contiene "function ... = mia_funzione(...)"
%
% Chiamata dalla command window o da un altro script:
%   [s, d] = mia_funzione(10, 3);   % s=13, d=7


%% ============================================================
%  SEZIONE 9 — GRAFICI E VISUALIZZAZIONE
% ============================================================

% --- Comandi principali ---
figure              % apre una nuova finestra grafica (figura)
                    % f = figure  salva il riferimento per poterla chiudere dopo

% Plot 2D base: plot(x, y)
x_plot = linspace(0, 2*pi, 300);
y_plot = sin(x_plot);

figure
plot(x_plot, y_plot)     % curva continua (default: blu)
grid on                  % mostra griglia
box on                   % aggiunge il riquadro intorno al grafico
xlabel('x [rad]')        % etichetta asse x
ylabel('sin(x)')         % etichetta asse y
title('Grafico del seno')% titolo del grafico

% --- Stili di linea e colore ---
% Sintassi: plot(x, y, 'stile')
%   Colori:  'r' rosso, 'b' blu, 'g' verde, 'k' nero, 'm' magenta
%   Linee:   '-' continua, '--' tratteggiata, ':' punteggiata, '-.' tratto-punto
%   Markers: 'o' cerchio, '*' asterisco, '+' croce, 's' quadrato
% Esempi:
%   plot(x, y, 'r--')    → linea rossa tratteggiata
%   plot(x, y, 'ko')     → punti neri
%   plot(x, y, 'b-*')    → linea blu con asterischi

% --- Sovrapporre più grafici nella stessa figura ---
figure
plot(x_plot, sin(x_plot), 'b-', 'LineWidth', 1.5)
hold on                          % mantiene i grafici precedenti
plot(x_plot, cos(x_plot), 'r--', 'LineWidth', 1.5)
legend('sin(x)', 'cos(x)')      % legenda
grid on
xlabel('x'); ylabel('y')
title('sin e cos')

% --- Impostare i limiti degli assi ---
axis([0, 2*pi, -1.5, 1.5])     % [xmin xmax ymin ymax]

% --- Subplot: più grafici nella stessa finestra ---
figure
subplot(2, 1, 1)     % griglia 2 righe x 1 colonna, grafico n.1
plot(x_plot, sin(x_plot))
title('Seno')
subplot(2, 1, 2)     % stesso layout, grafico n.2
plot(x_plot, cos(x_plot))
title('Coseno')

% --- Chiudere figure ---
close all            % chiude tutte le figure aperte


%% ============================================================
%  SEZIONE 10 — ESERCIZIO 1 (Variabili e Operazioni)
% ============================================================
% Esercizio dalle slide:
% 1) x = 4 + sqrt(2) - sin(0.2*pi)^2 + e^2
% 2) y = 2*log2(37) + arctan(0.8)
% 3) z = x * y

clear; clc

x = 4 + sqrt(2) - sin(0.2*pi)^2 + exp(2);
fprintf('x = %.6f\n', x)

y = 2*log2(37) + atan(0.8);
fprintf('y = %.6f\n', y)

z = x * y;
fprintf('z = x*y = %.6f\n', z)


%% ============================================================
%  SEZIONE 11 — ESERCIZIO 2 (Matrici)
% ============================================================
% Parte 1-3: creazione, sottomatrice, indicizzazione lineare

clear; clc

a_es = log(5);
b_es = [8, sqrt(2), pi/3, pi/5, pi/7, pi/9, pi/11];
C    = [1 2 5; 3 1 4; 2 0 1];

% Parte 2: sottomatrice evidenziata in arancione (righe 2-3, colonne 2-3)
D = C(2:3, 2:3);
disp('D (sottomatrice arancione):'); disp(D)

% Parte 3: elementi in blu = riga 1 colonna 3 (indice 7) e
%          riga 2 colonna 3 (indice 8) → indici lineari
% (Per C 3x3: indice lineare = (col-1)*3 + riga)
c_vec = [C(7), C(8)];   % corrisponde a C(1,3)=5 e C(2,3)=4
disp('c (elementi blu, indic. lineare):'); disp(c_vec)

% Parte 4-6: autovalori, autovettori, esponenziale di matrice
det_C = det(C);
fprintf('det(C) = %.4f\n', det_C)

[T_inv, eigC] = eig(C);
% T_inv: colonne = autovettori; eigC: diagonale = autovalori
disp('Autovettori (T^-1):'); disp(T_inv)
disp('Autovalori (diag):');  disp(diag(eigC)')

T = inv(T_inv);

% Verifica: expm(C) == T_inv * expm(eigC) * T
eC_diretto  = expm(C);
eC_formula  = T_inv * expm(eigC) * T;
disp('expm(C) diretto:');    disp(eC_diretto)
disp('T^-1 * e^C_D * T:');   disp(eC_formula)
fprintf('Differenza massima: %.2e\n', max(max(abs(eC_diretto - eC_formula))))


%% ============================================================
%  SEZIONE 12 — ESERCIZIO 3 (Condizioni logiche e costrutti)
% ============================================================

clear; clc

% Parte 1: matrice 5x5 di interi casuali tra 1 e 25
E = randi(25, 5);
disp('Matrice E:'); disp(E)

% Parte 2: elementi PARI usando mod
g = E(mod(E, 2) == 0);   % vettore degli elementi pari
disp('Elementi pari di E:'); disp(g')

% Parte 3: indici lineari degli elementi DISPARI con find
idx_dispari = find(mod(E, 2) ~= 0);
disp('Indici lineari elementi dispari:'); disp(idx_dispari')

% Parte 4: sostituire elementi dispari con 0
E_mod = E;
E_mod(mod(E_mod, 2) ~= 0) = 0;
disp('E con dispari sostituiti da 0:'); disp(E_mod)


%% ============================================================
%  SEZIONE 13 — ESERCIZIO 4 (Funzioni e Grafici)
% ============================================================

clear; clc

% Parte 1: funzione f(x) = sin(2x + pi/4), 30 punti in [pi/8, 9pi/8]
f = @(x) sin(2*x + pi/4);
x30 = linspace(pi/8, 9*pi/8, 30);
y30 = f(x30);

% Parte 2-3: polinomi interpolanti di grado k e errore quadratico
gradi  = [2, 4, 6, 8];
errori = zeros(1, length(gradi));

for idx = 1:length(gradi)
    k      = gradi(idx);
    pk     = polyfit(x30, y30, k);
    y_pk   = polyval(pk, x30);
    errori(idx) = sum((y30 - y_pk).^2);
    fprintf('Grado %d  →  errore = %.6f\n', k, errori(idx))
end

% Parti 5-6: grafico con alta risoluzione
x_hr = pi/8 : 1e-3 : 9*pi/8;   % risoluzione dx = 10^-3

figure
plot(x_hr, f(x_hr), 'k--', 'LineWidth', 2)
hold on

colori = {'r', 'm', 'b', 'g'};
for idx = 1:length(gradi)
    k  = gradi(idx);
    pk = polyfit(x30, y30, k);
    plot(x_hr, polyval(pk, x_hr), colori{idx}, 'LineWidth', 1.2)
end

legend('f', 'p2', 'p4', 'p6', 'p8', 'Location', 'best')
grid on; box on
xlabel('x'); ylabel('y')
title('Polinomi interpolanti')


%% ============================================================
%  SEZIONE 14 — ESERCIZIO 5 (Funzione esterna radici2)
% ============================================================
% La funzione radici2.m va salvata nella STESSA CARTELLA di questo script.
%
% Contenuto di radici2.m:
% -------------------------------------------------------
%   function [x1, x2] = radici2(a, b, c)
%   % RADICI2  Calcola le radici di un polinomio quadratico ax^2 + bx + c
%   %
%   %   [x1, x2] = radici2(a, b, c)
%   %   usa la formula quadratica: x = (-b ± sqrt(b^2 - 4ac)) / (2a)
%
%       delta = b^2 - 4*a*c;
%       x1 = (-b + sqrt(delta)) / (2*a);
%       x2 = (-b - sqrt(delta)) / (2*a);
%   end
% -------------------------------------------------------

% Parte 2: calcolo radici (decommenta dopo aver creato radici2.m)
% [r1a, r2a] = radici2(1, 2, -3);
% fprintf('p1: x1=%.4f  x2=%.4f\n', r1a, r2a)
%
% [r1b, r2b] = radici2(-4/3, 17/5, 31/27);
% fprintf('p2: x1=%.4f  x2=%.4f\n', r1b, r2b)

% Parte 3: verifica con roots
p1_coeffs = [1, 2, -3];
p2_coeffs = [-4/3, 17/5, 31/27];

r_p1 = roots(p1_coeffs);
r_p2 = roots(p2_coeffs);

fprintf('roots(p1): x1=%.4f  x2=%.4f\n', r_p1(1), r_p1(2))
fprintf('roots(p2): x1=%.4f  x2=%.4f\n', r_p2(1), r_p2(2))


%% ============================================================
%  FINE FILE
%  Per il prossimo laboratorio (31/03/2025):
%  saranno trattati sistemi di controllo e Simulink.
% ============================================================