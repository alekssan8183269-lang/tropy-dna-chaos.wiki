# 📚 Научные источники и литература (Scientific References)

Вычислительные алгоритмы, физические формулы и термодинамические константы, интегрированные в программный комплекс **TroPy DNA Chaos**, строго опираются на следующие фундаментальные рецензируемые работы в области вычислительной биофизики и геномики.

---

## 1. Нелинейная механика ДНК и стержни Кирхгофа
* **Илюхин А. А.** (1979). *Пространственные задачи нелинейной теории упругих стержней*. Киев: Наукова думка. 
  *(Базовый математический фундамент для описания закручивания и трехмерных изломов оси ДНК).*
* **Kirchhoff, G.** (1859). *Über das Gleichgewicht und die Bewegung eines elastischen Stabes*. Journal für die reine und angewandte Mathematik, 56, 285-313.
  *(Классическая теория упругих тонких стержней, примененная к макромолекулам).*
* **Balaeff, A., Mahadevan, L., & Schulten, K.** (2006). *Modeling DNA loops using continuum mechanics*. Physical Review E, 73(3), 031919.
  *(Обоснование применимости механики сплошных сред к Марковским шарнирам ДНК).*

---

## 2. Термодинамика изгибаемости и 3-mer / 5-mer жесткость
* **Brukner, I., Sanchez, R., Suck, D., & Pongor, S.** (1995). *Sequence-dependent bending propensity of DNA as determined by a surrogate trinucleotide model*. EMBO Journal, 14(8), 1812-1818.
  *(Консенсусная матрица 3-mer жесткости, зашитая в наше расчетное ядро).*
* **Gorin, A. A., Zhurkin, V. B., & Olson, W. K.** (1995). *B-DNA conformational possibilities as revealed by conformational analysis of a large number of crystal structures*. Journal of Molecular Biology, 247(1), 34-48.
  *(Физические параметры энергии стекинга и деформации полувитка спирали).*

---

## 3. Экранирование солей, Дебаевская длина и потенциал Юкавы
* **Debye, P., & Hückel, E.** (1923). *Zur Theorie der Elektrolyte. I. Gefrierpunktserniedrigung und verwandte Erscheinungen*. Physikalische Zeitschrift, 24, 185-206.
  *(Фундаментальный закон экранирования зарядов в растворах).*
* **Yukawa, H.** (1935). *On the interaction of elementary particles. I.* Proceedings of the Physico-Mathematical Society of Japan, 17, 48-57.
  *(Математическая формула потенциала затухания, использованная для внутриядерного солевого баланса ДНК).*
* **Cherstvy, A. G.** (2011). *Electrostatics of DNA compaction in salt solutions*. Physical Chemistry Chemical Physics, 13(21), 9942-9968.
  *(Современные данные по радиусу Дебая $\lambda_D \approx 1.0$ нм внутри живой клетки).*

---

## 4. Периодичность нуклеосом и 10-mer шаг спирали
* **Trifonov, E. N., & Sussman, J. L.** (1980). *The pitch of chromatin DNA is reflected in its nucleotide sequence*. Proceedings of the National Academy of Sciences, 77(7), 3816-3820.
  *(Первоисточник открытия периодичности в 10.2 пары оснований для посадки на белковые катушки-гистоны).*
* **Segal, E., Fondufe-Mittendorf, Y., Chen, L., Thåström, A., Field, Y., Moore, I. K., ... & Widom, J.** (2006). *A genomic code for nucleosome positioning*. Nature, 442(7104), 772-778.
  *(Математические модели предсказания сродства нуклеосом, легшие в основу нашего 10-mer скользящего окна).*

---

## 5. Формат Cooler и Hi-C матрицы контактов (HDF5)
* **Abdennur, N., & Mirny, L. A.** (2020). *Cooler: scalable storage for Hi-C data and dreadfully fast genomics*. Bioinformatics, 36(1), 311-316.
  *(Официальное описание бинарной структуры файлов `.cool`, обрабатываемых нашей библиотекой `h5py`).*
