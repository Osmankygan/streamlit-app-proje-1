# Türkçe Duygu Analizi — Streamlit Uygulaması

Bu repo, basit bir Streamlit arayüzü kullanarak Türkçe metinler üzerinde duygu analizi yapar.

Şu dosyalar bulunmaktadır:

- `app.py` — Streamlit uygulaması
- `requirements.txt` — bağımlılıklar

Hızlı başlatma:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Not: Model yerel `nlp_api-130` klasöründe önbelleğe alınmışsa otomatik kullanılır; yoksa HuggingFace'ten indirilecektir.
