# Pembelokan Cahaya

Cahaya yang lewat di dekat benda bermassa tidak bergerak lurus menurut pengamat jauh. Di sini kita turunkan persamaan orbitnya, lalu hitung sudut beloknya.

## Metrik dan besaran kekal

Ambil bidang ekuator \(\theta = \pi/2\) pada metrik Schwarzschild:

$$
ds^2 = -\left(1-\frac{r_s}{r}\right)c^2dt^2 + \left(1-\frac{r_s}{r}\right)^{-1}dr^2 + r^2 d\phi^2 .
$$

Metrik ini tidak bergantung pada \(t\) dan \(\phi\), jadi ada dua besaran yang kekal di sepanjang geodesik:

$$
E = \left(1-\frac{r_s}{r}\right)c^2\,\dot t, \qquad L = r^2\dot\phi .
$$

Titik menyatakan turunan terhadap parameter afin \(\lambda\).

## Persamaan orbit

Untuk cahaya \(ds^2 = 0\), sehingga

$$
\dot r^2 + \left(1-\frac{r_s}{r}\right)\frac{L^2}{r^2} = \frac{E^2}{c^2} .
$$

Tulis \(u = 1/r\), maka \(\dot r = -L\,du/d\phi\). Dengan parameter impak \(b = cL/E\),

$$
\left(\frac{du}{d\phi}\right)^2 + u^2\left(1 - r_s u\right) = \frac{1}{b^2} .
$$

Turunkan terhadap \(\phi\), lalu bagi dengan \(2\,du/d\phi\):

\begin{equation}
\frac{d^2u}{d\phi^2} + u = \frac{3GM}{c^2}\,u^2 . \label{eq:orbit}
\end{equation}

!!! note "Membaca persamaannya"
    Ruas kiri saja memberi garis lurus. Seluruh pembelokan datang dari suku \(3GMu^2/c^2\), yang membesar cepat ketika cahaya mendekati massa.

## Medan lemah

Tanpa gravitasi, solusinya garis lurus \(u_0 = \sin\phi/b\). Masukkan \(u_0\) ke ruas kanan \(\eqref{eq:orbit}\) untuk memperoleh koreksi pertama:

$$
u = \frac{\sin\phi}{b} + \frac{3GM}{2c^2b^2}\left(1 + \frac{1}{3}\cos 2\phi\right) .
$$

Jauh dari massa \(u \to 0\) dan \(\phi\) kecil, sehingga \(\phi_\infty \approx -2GM/(c^2 b)\). Kedua ujung lintasan menyumbang sama besar:

$$
\boxed{\;\alpha \approx \frac{4GM}{c^2 b}\;}
$$

Untuk cahaya yang menyinggung tepi Matahari, hasilnya \(\alpha \approx 1{,}75\) detik busur.

## Medan kuat

Di dekat lubang hitam pendekatan tadi gagal, jadi \(\eqref{eq:orbit}\) diselesaikan secara numerik. Tabel ini membandingkan keduanya.

| \(b\) dalam \(GM/c^2\) | Medan lemah | Numerik |
|---:|---:|---:|
| 100 | 2,29° | 2,36° |
| 30 | 7,64° | 8,49° |
| 10 | 22,92° | 33,83° |
| 6 | 38,20° | 98,51° |

Di bawah \(b_c = 3\sqrt{3}\,GM/c^2 \approx 5{,}196\,GM/c^2\), cahaya jatuh ke lubang hitam.

Kode Python untuk kolom terakhir, dalam satuan \(GM/c^2 = 1\):

```python
import numpy as np
from scipy.integrate import solve_ivp

def sudut_belok(b):
    f = lambda phi, y: [y[1], 3*y[0]**2 - y[0]]
    lolos = lambda phi, y: y[0]          # u = 0, cahaya kembali ke tak hingga
    lolos.terminal, lolos.direction = True, -1
    s = solve_ivp(f, (0, 50), [0, 1/b], events=lolos, rtol=1e-10, atol=1e-12)
    return np.degrees(s.t_events[0][0] - np.pi)

for b in (100, 30, 10, 6):
    print(b, round(sudut_belok(b), 2))
```

## Latihan

1. Buktikan bahwa cahaya dapat mengorbit melingkar pada \(r = 3GM/c^2\).

??? note "Jawaban"
    Orbit melingkar berarti \(u\) tetap, sehingga \(d^2u/d\phi^2 = 0\). Persamaan \(\eqref{eq:orbit}\) menjadi \(u = 3GMu^2/c^2\), dengan solusi \(u = c^2/(3GM)\) atau \(r = 3GM/c^2\).
