# Детекція малорозмірних інфрачервоних цілей (`YOLOv8n + SVDBandpassFilter`)

Репозиторій містить підготовлений ноутбук для завантаження, розвідувального аналізу (EDA) та конвертації датасетів **IRSTD-1k** і **SIRST** у формат YOLO.

## Вміст репозиторію
* `irstd_data_preparation_final.ipynb` — підготовка даних, EDA (площа, розміри, SCR, накопичена енергія сингулярного спектра $E(k)$), розбиття на `train` / `val` / `test` та генерація YAML-конфігурацій.

## Як завантажити проєкт собі на комп'ютер

### Варіант 1. Через Git (рекомендовано)
Відкрийте термінал (або PowerShell / VS Code Terminal) і виконайте:

```bash
git clone [https://github.com/marianazamorylo/yolov8-svd-irstd.git](https://github.com/marianazamorylo/yolov8-svd-irstd.git)
cd yolov8-svd-irstd
```

### Варіант 2. Без Git (ZIP-архів)
1. На сторінці репозиторію натисніть зелену кнопку **`<> Code`**.
2. Оберіть **Download ZIP**.
3. Розпакуйте архів у зручну папку на комп'ютері.

## Як запустити ноутбук
* **У Google Colab:** відкрийте [colab.research.google.com](https://colab.research.google.com) → **File → Upload notebook** → оберіть `irstd_data_preparation.ipynb` та увімкніть GPU (**Runtime → Change runtime type → T4 / L4 GPU**).
* **Локально у VS Code:** відкрийте папку проєкту, встановіть залежності та запускайте комірки по черзі:

```bash
pip install ultralytics opencv-python-headless matplotlib pandas gdown jupyter
```
