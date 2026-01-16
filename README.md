# 專案：資料科學期末作業

這份儲存庫包含我的資料科學期末作業，內容涵蓋兩個獨立的分析專案。

## 專案結構

- `1..ipynb`: 醫療數據分類分析
- `2.ipynb`: AI 職缺市場薪資分析
- `data/`: 包含專案所使用的 CSV 資料集
- `pyproject.toml`: 專案的 Python 相依性設定

---

## 專案一：醫療數據分析與預測

### 目標

本專案旨在利用病患的醫療記錄，建立一個機器學習模型來預測「Test Results」(檢測結果)。

### 資料集

- `data/1_data.csv`: 包含匿名的病患個人資料、入院資訊以及醫療狀況。

### 方法論

1.  **資料前處理**:
    - 載入資料集並進行初步探索 (EDA)。
    - 清理並捨棄與預測目標較不相關的欄位，如 `Name`, `Doctor`, `Hospital` 等。
    - 使用 `LabelEncoder` 將性別、血型、醫療狀況等類別型特徵轉換為數值格式。
2.  **特徵選擇**:
    - 透過 `chi2` (卡方檢定) 和 `f_classif` (ANOVA F-檢定) 來評估各項特徵對於預測「Test Results」的重要性。
    - 視覺化特徵分數，以識別最具影響力的變數。
3.  **模型訓練**:
    - 比較多種分類模型（如邏輯回歸、隨機森林、XGBoost）的效能，以找出最適合的預測模型。

### 如何執行

所有分析流程與程式碼皆詳載於 `1..ipynb` Jupyter Notebook 中。

---

## 專案二：AI 職位薪資分析

### 目標

本專案旨在對 AI 相關職位的市場數據進行探索性資料分析 (EDA)，並找出影響薪資 (`salary_usd`) 的關鍵因素。

### 資料集

- `data/2_data.csv`: 包含 AI 職位的詳細資訊，如職稱、薪資、經驗要求、公司地點、所需技能等。

### 方法論

1.  **資料前處理與特徵工程**:
    - 載入資料集並檢查資料品質，如缺失值和重複值。
    - 將日期相關欄位 (`posting_date`, `application_deadline`) 轉換為 `datetime` 格式。
    - 建立新特徵 `days_open`，計算職缺的開放天數。
2.  **探索性資料分析 (EDA)**:
    - 透過大量的視覺化圖表（如直方圖、箱型圖、長條圖、詞雲等）來探索不同變數之間的關係。
    - 分析經驗水平、職稱、公司地點、技能需求等因素與薪資的關聯性。
3.  **模型訓練**:
    - 運用迴歸模型（如線性迴歸、隨機森林、梯度提升）來預測薪資，並評估模型的準確性。

### 如何執行

所有分析流程與程式碼皆詳載於 `2.ipynb` Jupyter Notebook 中。

---

## 環境設定與執行

### 需求

- Python 3.9+
- `uv` (或 `pip`) 套件管理器

### 安裝步驟

1.  **複製儲存庫**:
    ```bash
    git clone <your-repo-url>
    cd <your-repo-folder>
    ```

2.  **建立虛擬環境**:
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows, use `.venv\Scripts\activate`
    ```

3.  **安裝相依套件**:
    專案的相依套件記錄在 `pyproject.toml` 中。你可以使用 `uv` 或 `pip` 進行安裝。
    ```bash
    # 使用 uv (建議)
    uv pip install -r requirements.txt

    # 如果沒有 requirements.txt，可以手動從 pyproject.toml 安裝
    # uv pip install jupyter pandas numpy scikit-learn xgboost seaborn matplotlib
    ```
    *備註：如果 `requirements.txt` 不存在，建議根據 `pyproject.toml` 的 `[project.dependencies]` 區塊手動安裝主要套件。*

4.  **啟動 Jupyter Notebook**:
    ```bash
    jupyter lab
    ```
    或
    ```bash
    jupyter notebook
    ```
    啟動後，即可在瀏覽器中開啟並執行 `1..ipynb` 和 `2.ipynb`。
