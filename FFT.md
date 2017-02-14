## Discrete Fourier Transform

Wichtigste Eigenschaft der DFT:
Aus _N_ Abtastwerten x[n] einer Zeitfenstersequenz der Länge _T_DFT_ werden _N_ komplexe Spektralwerte im Frequenzbereich [0,fs] berechnet.
N ist die Blocklänge (Anzahl Abtastwerte).

Die DFT teilt die Abtastfrequenz _fs_ in Frequenzbins der Länge df = fs/N auf.


## Fast Fourier Transform

Effizientere Implementierung der DFT. Die Komplexität der FFT sinkt auf O(n*log(n)) und findet deshalb Anwendung in Echtzeitapplikationen bei vernünftiger Fensterlänge.