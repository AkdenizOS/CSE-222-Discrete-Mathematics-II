# CSE 222 — Discrete Mathematics II (Ayrık Matematik II)

- **Kurum:** Akdeniz Üniversitesi, Mühendislik Fakültesi, Bilgisayar Mühendisliği (İngilizce)
- **Dönem / Yarıyıl:** 2. Sınıf Bahar (4. Yarıyıl) · Zorunlu Ders
- **Kredi / AKTS:** 4 Kredi · 6 AKTS
- **Dersi Veren:** Dr. Öğr. Üyesi Murat Ak (Ders Koordinatörü: Prof. Dr. Melih Günay)
- **Resmi Ders Bilgi Formu:** [`resources/syllabus-cse222.pdf`](resources/syllabus-cse222.pdf)
- **Etkileşimli Ders Platformu:** [akdenizos.org/lec/cse-222/](https://akdenizos.org/lec/cse-222/)

## Dersin Kapsamı ve Akışı

Resmi ders bilgi paketinde sayma yöntemleri ve çizge kuramı birlikte yer alsa da, CSE 221 (Discrete Mathematics I) sonrasında **CSE 222 (Discrete Mathematics II)** dersi Akdeniz Üniversitesi'nde **Çizge Kuramı (Graph Theory) ve Graf Algoritmaları** odağında işlenir. Tüm konular dersin 110 sayfalık ana slayt seti ([`graphs-allslides.pdf`](resources/slides/graphs-allslides.pdf)) ve 2024–2025 ders içi el yazısı notlarıyla paraleldir.

### Vize Konuları
1. **Graf Temelleri ve İki Parçalı Graflar** (Slayt 1–14, 25–30): Basit graflar, dereceler, Tokalaşma Lemması ($\sum d(v) = 2|E|$), tam graflar ($K_n$), $k$-düzenli graflar, $K_{n_1,n_2}$, 2-renklendirme / tek döngü testi, komşuluk ve insidans matrisleri, $A^k$ ile yürüyüş sayma.
2. **Yürüyüş, Yol, Döngü, İzomorfizm ve Topolojik Sıralama** (Slayt 15–24): Walk/trail/path/cycle farkı, yönlü graflar (digraph), DAG ve $d_{in}(v)=0$ teoremi, `FindTopOrd(G)` algoritması, topolojik sıralama sayma, izomorfizm ve farklı etiketleme sayma.
3. **Bağlantılılık, BFS/DFS ve En Kısa Yol** (Slayt 31–51): Bağlantılı ve güçlü bağlantılı bileşenler (SCC), FIFO (BFS) ve LIFO (DFS) keşfi (`Graph.java`, `GraphM.c`, `GraphA.c`), Dijkstra algoritması ve ağırlıklı harita tablosu, DAG'da $O(n+m)$ en kısa yol.
4. **Ağaçlar, Merkez/Yarıçap, Prüfer Kodları ve MST** (Slayt 52–60): Ağaç ve orman özellikleri, eksantriklik–yarıçap–çap–merkez, Cayley formülü ($n^{n-2}$) ve Prüfer dizisi, Kruskal ve Prim MST algoritmaları.
5. **Düzlemsel Graflar** (Slayt 61–71, 92): Yüzler, Euler formülü ($n - e + f = 2$), kenar üst sınırları ($e \le 3n-6$ ve üçgensiz $e \le 2n-4$), $K_5$ ve $K_{3,3}$, alt-bölme, minör, Kuratowski & Wagner teoremleri, Hamilton döngüsü kiriş testi.

### Final Konuları
6. **Akış Ağları (Networks and Flows)** (Slayt 72–81): Kapasite ve akış korunumu, kesitler (cuts), artık graf ($N_f$), artırıcı yollar, Ford-Fulkerson algoritması, Max-Flow Min-Cut teoremi, konferans oturma (Dining) ve iki parçalı eşleştirme (Marriage) modellemesi.
7. **Euler ve Hamilton Grafları** (Slayt 82–92): Euler döngüsü/yolu derece koşulları, Fleury algoritması, Çinli Postacı Problemi (Chinese Postman), Hamilton döngüsü, Dirac teoremi ($d(v) \ge n/2$) ve Gezgin Satıcı Problemi (TSP).
8. **Graf Renklendirme (Graph Coloring)** (Slayt 93–102): Kromatik sayı $\chi(G)$ sınırları ($\Delta+1$, Brooks teoremi), `GreedyColor` ve düğüm sıralaması tuzağı, 6-renk tümevarım ispatı ve 4-renk teoremi, kromatik polinom $p_G(k)$ ve silme–büzme özdeşliği, bağımsız (stable) kümeler ($\chi \cdot \alpha \ge n$).
9. **Algoritma Karmaşıklığı ve NP-Tamlık** (Slayt 103–108): $P$, $NP$, polinom zamanlı indirgeme ($Y \le_p X$), $\text{HamiltonianCycle} \le_p \text{LongestPath}$ ve $\text{3SAT} \le_p \text{CLIQUE}$ ispatı.

## Değerlendirme ve Ödevler
- **Ders bilgi formuna göre vize %40, final %60.** Klasik kâğıt sınav (2024 & 2025 vizeleri 6–7 soru, 2024 finali 7 soru; süre 90 dakika).
- **Programlama Ödevleri (2025 Bahar):** GreedGame (PA1), GreedJumpGame (PA2), Graph Theory Visualizer (PA3), LaTeX/TikZ Graf Sunumu (PA4 — [`assignments/`](assignments/)).

## Kaynak Kitaplar
- **R. P. Grimaldi**, *Discrete and Combinatorial Mathematics* (5th Edition, Pearson) — [`resources/books/grimaldi-5e.pdf`](resources/books/grimaldi-5e.pdf) (çözüm kitabı `resources/archive/discrete-math-ii-2024/` altında).
- **K. H. Rosen**, *Discrete Mathematics and Its Applications* (8th Edition, McGraw-Hill) — [`resources/books/rosen-8e.pdf`](resources/books/rosen-8e.pdf).
- **J. A. Bondy & U. S. R. Murty**, *Graph Theory with Applications* (slayt kaynakçası).
