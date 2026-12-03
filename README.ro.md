*[English](README.md) · **Română***

# Proiectarea unui robot industrial – manipulator T–R fixat pe perete

Proiectarea unui robot industrial fix, cu un modul de translație (T) și un modul de rotație (R), pentru manipularea unui cilindru din oțel de 237 kg. Proiect de an la disciplina *Proiectarea Roboților*, Universitatea Transilvania din Brașov, 2026.

<p align="center">
  <img src="CATIA/imagini/Robot_v2_iso.png" height="420" alt="Robot ver. 2 – CATIA V5, vedere izometrică">
  &nbsp;&nbsp;
  <img src="MATLAB/imagini/animatie_mechanics_explorer.png" height="420" alt="Modelul Simscape Multibody (ver. 0) în Mechanics Explorer">
</p>

## Tema

- Structura cinematică **B(H) – T(HH) – R(VV) – P(V)**: bază fixată pe perete, translație orizontală, axă de rotație verticală, prehensor vertical.
- Obiectul manipulat: cilindru din oțel, R = 200 mm, H = 240 mm (237 kg).
- Modulul de translație T: cursa 225 mm, v<sub>max</sub> = 0,9 m/s, a<sub>max</sub> = 12,5 m/s².
- Modulul de rotație R: φ = 280°, ω<sub>max</sub> = 140 °/s, ε<sub>max</sub> = 490 °/s².

## Ce s-a realizat (vizele I–IV și desenele)

1. Schema funcțională și structurală, sistemele de coordonate ale cuplelor și spațiul de lucru.
2. Analiza prinderii (prindere prin frecare, cu bacuri în V, μ = 0,3) și alegerea prehensorului: **SCHUNK PGN-plus-P 380-2-AS-K** (pneumatic, forță de strângere 26,1 kN la 6 bar); proiectarea bacurilor în V.
3. Modelul 3D, versiunea 0, în **CATIA V5**: modulele de translație și de rotație, baza, elementele de legătură la 90°, prehensorul, bacurile și obiectul; asamblare prin constrângeri și analiza interferențelor (fără interferențe).
4. Parametrii inerțiali față de axa de rotație.
5. Modelul dinamic în **MATLAB / Simulink – Simscape Multibody (SimMechanics)**, construit din piesele CATIA: legi de mișcare trapezoidale, forțele și momentele din cuple, validare față de CATIA și de calculul analitic.
6. Proiectarea detaliată a modulului de rotație R: ciclul de încărcare din simulare, reductorul armonic **HDUC 50, i = 120**, servomotorul **Festo EMMT-AS-100-M** cu frână, rulmentul cu role încrucișate **INA SX01 1848**, legăturile cu șuruburi; modelul 3D versiunea 1 în CATIA V5 și modelul dinamic actualizat; toate componentele reverificate cu încărcările ver. 1. Bacuri în V îmbunătățite pentru ver. 1: 5,7 kg în loc de 13,2 kg, cu același V de 90° și aceleași garnituri, prinse pe prehensor după interfața din catalog (șuruburi M20, bucșe de centrare Ø28). Proiectarea legăturii prehensor – modul II: braț orizontal din aluminiu prins sub butuc, cu prehensorul fixat sub capătul liber (centrare, știfturi și asamblări cu șuruburi verificate pe ciclul de încărcare ver. 1); colțar cu nervuri între modulele T și R; prehensorul remodelat cu interfețele de montare din catalog.
7. Proiectarea detaliată a modulului de translație T: corp din aluminiu cu secțiune U, în consolă de la perete, șurub cu bile **THK SBK3220** (pasul 20 mm) antrenat direct de servomotorul **Festo EMMT-AS-100-L** cu frână, prin cuplajul cu burduf **R+W BK2/60**, lagăr principal **ZKLN2557-2Z** și lagăr liber 16005, ghidaj cu două rigle și patru sănii cu role **INA RUE35**, montate inversat; componentele alese pe ciclul de încărcare ver. 1 și reverificate pe ciclul ver. 2. Legătura cu șuruburi dintre sanie și colțarul modulului R și o bază nouă: consolă sudată din oțel S355, cu nervuri, care susține corpul modulului pe o placă de 345 mm și se fixează în perete cu șase ancore M20. Modelul 3D versiunea 2 în CATIA V5 (fără interferențe pe toată cursa) și modelul dinamic actualizat.
8. Desenul de ansamblu în CATIA Drafting (A0 extins, scara 1:2): secțiunea principală A-A prin planul de simetrie, cu piesele cumpărate și cele pline nesecționate, vederea din dreapta, vederea de sus și secțiunea B-B prin ghidaj; cote de gabarit, de legătură și de montaj, numere de poziție, tabel de componență cu 38 de poziții, indicator, caracteristici și condiții tehnice.
9. Desenele de execuție în CATIA Drafting pentru câte o piesă din fiecare grupă: sania modulului T (A1, 1:1), butucul de ieșire al modulului R (A2, 1:1) și brațul L3 (A1, 1:1), cu secțiuni, ajustaje (H7, h6), toleranțe geometrice față de baze de referință, rugozități, material și condiții tehnice.

## Rezultate principale

| Mărimea | Ver. 0 | Ver. 1 | Ver. 2 |
|---|---|---|---|
| Masa totală a robotului | 473,4 kg | 472,8 kg | 500,6 kg |
| Distanța dintre axa R și axa prehensorului, L<sub>E</sub> | 300 mm | 300 mm | 300 mm |
| Momentul de inerție față de axa R, J<sub>R</sub> | 35,04 kg·m² | 32,70 kg·m² | 32,70 kg·m² |
| Forța maximă de acționare, cupla T * | 5528 N | 5497 N | 5582 N |
| Momentul maxim de acționare, cupla R * | 1059 N·m | 1005 N·m | 1005 N·m |
| Abaterea maselor / momentelor de inerție, Simscape față de CATIA | < 0,05 % | < 0,05 % | < 0,05 % |

\* mișcarea simultană a celor două cuple (cazul cel mai defavorabil); cu o singură cuplă în mișcare, la ver. 2: 5061 N = m·a (405,0 kg deplasate) și 279,5 N·m = J<sub>R</sub>·ε.

Verificările modulului de translație (încărcări ver. 2):

| Componenta | Criteriul | Valoarea | Limita |
|---|---|---|---|
| Șurub cu bile SBK3220 | siguranță statică | 7,22 | ≥ 2…3 |
| Șurub cu bile SBK3220 | durată | 11 345 ore | 10 000 ore cerute |
| Rulment ZKLN2557-2Z | durată | 31 017 ore | 10 000 ore cerute |
| Motor EMMT-AS-100-L | moment de vârf | 25,8 N·m | 30,5 N·m |
| Motor EMMT-AS-100-L | moment efectiv | 5,84 N·m | 6,6 N·m |
| Cuplaj BK2/60 | moment de calcul | 38,7 N·m | 60 N·m |
| Ghidaj RUE35 | siguranță statică | 6,46 | ≥ 4 |
| Ghidaj RUE35 | durată | 54 694 ore | 10 000 ore cerute |

Verificările modulului de rotație (încărcări ver. 1):

| Componenta | Criteriul | Valoarea | Limita |
|---|---|---|---|
| Reductor HDUC 50-120 | moment de vârf | 1005 N·m | 1080 N·m |
| Reductor HDUC 50-120 | durată estimată | 29 600 ore | 10 000 ore cerute |
| Motor EMMT-AS-100-M | moment de vârf | 13,5 N·m | 22,4 N·m |
| Motor EMMT-AS-100-M | moment efectiv | 3,11 N·m | 6,3 N·m |
| Rulment SX01 1848 | siguranță statică | 14,62 | ≥ 7 |
| Rulment SX01 1848 | durată | 2 360 000 ore | 10 000 ore cerute |

Memoriul semnalează și cerințele pe care soluția nu le îndeplinește complet: randamentul de circa 0,72 la modulul R (se cere 0,9; la modulul T circa 0,90) și funcționarea motoarelor până la circa 70 °C ambiant la modulul R și 45 °C la modulul T (se cer 90 °C).

<p align="center">
  <img src="MATLAB/ver2/imagini/sectiune_modul_T.png" width="560" alt="Secțiunea longitudinală și secțiunea transversală a modulului de translație T">
</p>
<p align="center">
  <img src="MATLAB/ver1/imagini/sectiune_modul_R.png" width="480" alt="Secțiunea axială a modulului de rotație R">
</p>
<p align="center">
  <img src="MATLAB/ver1/imagini/forte_momente_R.png" width="560" alt="Forțele și momentele din cupla de rotație R, ver. 1">
</p>

## Structura depozitului

| Calea | Conținut |
|---|---|
| [`Ghid.10.1 Memoriu tehnic PrRo Stefan Horia.pdf`](Ghid.10.1%20Memoriu%20tehnic%20PrRo%20Stefan%20Horia.pdf) (`.docx`) | memoriul tehnic |
| `schema_functionla.jpg` | schema funcțională a robotului |
| `CATIA/` | piesele (`.CATPart`) și ansamblele (`.CATProduct`); ansamblele principale: `Robot_v2.CATProduct` (actual), `Robot_v1.CATProduct`, `Robot_v0.CATProduct`; modulul de translație: `Modul_T1.CATProduct`; modulul de rotație: `Modul_R1.CATProduct` |
| `CATIA/desene/` | desenul de ansamblu `Desen_ansamblu_Robot_v2` (folosește ansamblele ajutătoare `Desen_Robot_v2_sectionat` / `_nesectionat`) și desenele de execuție `Desen_executie_*` (sania, butucul, brațul), în format CATDrawing și PDF |
| `CATIA/STEP/` | exportul STEP al tuturor pieselor și ansamblelor (se deschide în orice program CAD) |
| `CATIA/imagini/` | imagini ale pieselor și ale robotului |
| `MATLAB/robot_v0_sim.slx` | modelul Simscape Multibody (folosește funcția legii de mișcare `lege_trapez.m`) |
| `MATLAB/imagini/` | schema modelului, legile de mișcare, forțele și momentele din cuple, vederea din Mechanics Explorer |
| `MATLAB/ver1/robot_v1_sim.slx` | modelul Simscape Multibody, versiunea 1 (cu propria copie a `lege_trapez.m`) |
| `MATLAB/ver1/imagini/` | schema modelului, forțele și momentele din cuple, secțiunea modulului de rotație, schema bloc și schemele de încărcare |
| `MATLAB/ver2/robot_v2_sim.slx` | modelul Simscape Multibody, versiunea 2 (cu propria copie a `lege_trapez.m`) |
| `MATLAB/ver2/imagini/` | schema modelului, forțele și momentele din cuple, secțiunea modulului de translație, schema bloc, schemele de încărcare, ciclul de încărcare, legătura cu baza |

## Programe folosite

CATIA V5-6R2022 · MATLAB R2026b, Simulink, Simscape Multibody · Microsoft Word

## Deschiderea fișierelor

- **CATIA:** se deschide `CATIA/Robot_v2.CATProduct` sau fișierele STEP, în orice program CAD.
- **MATLAB:** se deschide `MATLAB/ver2/robot_v2_sim.slx` (sau versiunile anterioare `MATLAB/ver1/robot_v1_sim.slx`, `MATLAB/robot_v0_sim.slx`) și se apasă *Run* (necesită Simscape Multibody). Animația 3D din Mechanics Explorer are nevoie de Java; în MATLAB R2026b se instalează add-on-ul *MATLAB Support for OpenJDK*. Blocurile *File Solid* încarcă piesele din folderul `CATIA` prin cale absolută; dacă depozitul este copiat în alt loc, căile din aceste blocuri trebuie actualizate.

## Stadiul proiectului

În lucru – vizele I–IV sunt finalizate, iar desenul de ansamblu și desenele de execuție sunt gata. Urmează: prezentarea proiectului.

## Autor

**Horia-Eusebiu Ștefan** – Universitatea Transilvania din Brașov.
Coordonatori: Prof. univ. dr. ing. Gheorghe Mogan, Asist. drd. Diana Buzdugan.
