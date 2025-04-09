Для загрузки документов различных форматов (PDF, Excel, DOC и другие) в векторную БД Marqo нужно выполнить несколько шагов. 

### 1. Загрузка документов в Marqo

Marqo работает с векторными представлениями данных, и для того чтобы загрузить документ, его нужно сначала преобразовать в текстовый формат и затем создать векторное представление. Для этого нужно выполнить несколько шагов:

#### 1.1 Извлечение текста из документов (PDF, Excel, DOC)

### Пример извлечения текста:

#### 1.1.1 Извлечение текста из PDF

```python
import fitz  # PyMuPDF

def extract_text_from_pdf(pdf_path):
    doc = fitz.open(pdf_path)
    text = ""
    for page in doc:
        text += page.get_text()
    return text

pdf_text = extract_text_from_pdf("document.pdf")
```

#### 1.1.2 Извлечение текста из Excel

```python
import pandas as pd

def extract_text_from_excel(excel_path):
    df = pd.read_excel(excel_path)
    text = df.to_string(index=False)  # Преобразуем таблицу в текст
    return text

excel_text = extract_text_from_excel("spreadsheet.xlsx")
```

#### 1.1.3 Извлечение текста из Word (DOCX)

```python
from docx import Document

def extract_text_from_docx(docx_path):
    doc = Document(docx_path)
    text = ""
    for para in doc.paragraphs:
        text += para.text + "\n"
    return text

docx_text = extract_text_from_docx("document.docx")
```

### 2. Преобразование текста в векторные представления

После того как текст извлечен из документов, необходимо преобразовать его в векторное представление, которое можно индексировать в Marqo. Для этого Marqo использует модели для извлечения векторов, например, модели на базе трансформеров.

Можно использовать библиотеку `transformers` от Hugging Face, чтобы получить векторное представление текста - Marqo автоматически выполняет это преобразование, если отправляем текст через API, но можно и вручную использовать любой метод для генерации векторов.

Пример использования модели из `transformers` для получения вектора:

```python
from transformers import AutoTokenizer, AutoModel
import torch

tokenizer = AutoTokenizer.from_pretrained("sentence-transformers/all-MiniLM-L6-v2")
model = AutoModel.from_pretrained("sentence-transformers/all-MiniLM-L6-v2")

def text_to_vector(text):
    inputs = tokenizer(text, return_tensors='pt', truncation=True, padding=True)
    with torch.no_grad():
        outputs = model(**inputs)
    vector = outputs.last_hidden_state.mean(dim=1).squeeze().numpy()
    return vector

vector = text_to_vector(pdf_text)
```

### 3. Структура данных для загрузки в Marqo

Теперь, когда у вас есть текст и векторное представление, можно загружать данные в Marqo. Важным аспектом является то, что Marqo принимает данные в JSON-формате, где каждый документ должен быть представлен набором полей.

Для документов PDF, Excel, DOCX можно использовать следующие поля:

- **id**: Уникальный идентификатор документа (например, имя файла или UUID).
- **text**: Основной текст документа, который извлечен из PDF, Excel, DOCX.
- **vector**: Векторное представление текста, которое генерируется при помощи нейросетевой модели.
- **metadata** (опционально): Дополнительные метаданные, например, дата загрузки, автор, источник документа и так далее.

Пример структуры документа:

```json
{
  "id": "document_1",
  "text": "Текст документа, извлеченный из PDF, Excel или DOCX",
  "vector": [0.0012, 0.0456, ..., 0.3217],  // Векторное представление
  "metadata": {
    "file_name": "document.pdf",
    "file_type": "pdf",
    "author": "John Doe",
    "source": "Internal Report"
  }
}
```

### 4. Индексация в Marqo

После того как документы будут подготовлены в соответствующем формате, их можно загрузить в индекс Marqo. Пример индексации документа:

```python
import marqo

client = marqo.Client("http://localhost:8882")
index_name = "documents_index"

# Создаем индекс (если он еще не существует)
client.create_index(index_name)

# Добавляем документ в индекс
document = {
    "id": "document_1",
    "text": pdf_text,
    "vector": vector.tolist(),
    "metadata": {
        "file_name": "document.pdf",
        "file_type": "pdf",
        "author": "John Doe",
        "source": "Internal Report"
    }
}

client.index(index_name).add_document(document)
```

### 5. Начальный набор полей для загрузки документов

Итого, для загрузки документов в Marqo можно использовать следующий минимальный набор полей:

- **id** (строка): Уникальный идентификатор документа.
- **text** (строка): Текст, извлеченный из документа.
- **vector** (список чисел): Векторное представление текста.
- **metadata** (опционально):
  - **file_name** (строка): Имя файла.
  - **file_type** (строка): Тип файла (например, "pdf", "docx", "xlsx").
  - **author** (строка, опционально): Автор документа.
  - **source** (строка, опционально): Источник документа (например, "внутренний отчет").
  - **date** (строка или дата, опционально): Дата создания или загрузки документа.