# Dịch Máy Tiếng Anh - Tiếng Pháp với LSTM Encoder-Decoder

## 📋 Giới thiệu

Dự án này triển khai một mô hình dịch máy từ tiếng Anh sang tiếng Pháp sử dụng kiến trúc **Encoder-Decoder LSTM** (Long Short-Term Memory). Mô hình được xây dựng từ đầu bằng PyTorch để giúp hiểu rõ cơ chế hoạt động của dịch máy thần kinh (Neural Machine Translation - NMT).

## 🎯 Mục tiêu

- Triển khai mô hình Encoder-Decoder LSTM từ đầu
- Huấn luyện mô hình dịch máy tiếng Anh sang tiếng Pháp
- Đánh giá chất lượng dịch bằng các metric như BLEU score
- Phân tích lỗi và cải thiện mô hình với cơ chế Attention

## 📁 Cấu trúc dự án

```
MACHINE_TRANSLATION_EN_2_FR/
│
├── en_fr_translation.ipynb    # Notebook chính chứa toàn bộ code
├── main.py                     # File Python chính
├── README.md                   # File tài liệu này
└── data/                       # Thư mục chứa dữ liệu (được tạo tự động)
    ├── train.en               # Dữ liệu huấn luyện tiếng Anh
    ├── train.fr               # Dữ liệu huấn luyện tiếng Pháp
    ├── val.en                 # Dữ liệu validation tiếng Anh
    ├── val.fr                 # Dữ liệu validation tiếng Pháp
    ├── test.en                # Dữ liệu test tiếng Anh
    └── test.fr                # Dữ liệu test tiếng Pháp
```

## 🗂️ Dữ liệu

Dự án sử dụng bộ dữ liệu **Multi30K**:
- **Tập huấn luyện**: ~29,000 cặp câu song ngữ Anh-Pháp
- **Tập validation**: ~1,014 cặp câu
- **Tập test**: ~1,000 cặp câu
- **Nguồn**: [Multi30K Dataset](https://github.com/multi30k/dataset)

Dữ liệu được tải xuống và xử lý tự động trong notebook.

## 🏗️ Kiến trúc mô hình

### 1. **Mô hình cơ bản: Encoder-Decoder LSTM**

#### **Encoder**
- Nhúng từ (Word Embedding)
- LSTM nhiều lớp để mã hóa câu tiếng Anh thành vector ngữ cảnh
- Dropout để tránh overfitting

#### **Decoder**
- Nhúng từ cho tiếng Pháp
- LSTM nhiều lớp để giải mã và sinh câu tiếng Pháp
- Lớp Linear để dự đoán từ tiếp theo

### 2. **Mô hình cải tiến: Thêm cơ chế Attention**

- **Improved Encoder**: Encoder tốt hơn với bidirectional LSTM
- **Attention Decoder**: Decoder có cơ chế Attention để tập trung vào các phần quan trọng của câu nguồn
- Cải thiện đáng kể chất lượng dịch, đặc biệt với câu dài

## 🔧 Công nghệ sử dụng

- **Python 3.x**
- **PyTorch**: Framework deep learning chính
- **spaCy**: Tokenization cho tiếng Anh và tiếng Pháp
- **NLTK**: Tính toán BLEU score
- **NumPy**: Xử lý dữ liệu số
- **Matplotlib**: Vẽ đồ thị

## 📦 Cài đặt

### 1. Clone repository hoặc tải xuống dự án

```bash
cd C:\Users\admin\Desktop\MACHINE_TRANSLATION_EN_2_FR
```

### 2. Cài đặt các thư viện cần thiết

```bash
pip install torch torchtext spacy nltk matplotlib numpy requests
```

### 3. Tải các mô hình ngôn ngữ spaCy

```bash
python -m spacy download en_core_web_sm
python -m spacy download fr_core_news_sm
```

## 🚀 Sử dụng

### Chạy notebook

1. Mở file `en_fr_translation.ipynb` trong Jupyter Notebook hoặc Google Colab
2. Chạy các cell theo thứ tự từ trên xuống dưới
3. Notebook sẽ tự động:
   - Tải và xử lý dữ liệu Multi30K
   - Xây dựng vocabulary
   - Huấn luyện mô hình
   - Đánh giá kết quả
   - Hiển thị các ví dụ dịch

### Các bước chính trong notebook

1. **Environment Setup**: Cài đặt và import thư viện
2. **Data Preparation**: Tải và xử lý dữ liệu
3. **Model Architecture**: Định nghĩa kiến trúc Encoder-Decoder
4. **Training**: Huấn luyện mô hình
5. **Evaluation**: Đánh giá với BLEU score
6. **Error Analysis**: Phân tích lỗi và cải thiện

## 📊 Kết quả

### Mô hình cơ bản (LSTM Encoder-Decoder)
- Training loss giảm dần qua các epoch
- Validation loss ổn định
- BLEU score: ~20-25 (tùy thuộc vào số epoch huấn luyện)

### Mô hình cải tiến (với Attention)
- BLEU score cải thiện: ~25-30
- Dịch tốt hơn với câu dài và phức tạp
- Attention weights giúp hiểu mô hình "nhìn" vào đâu khi dịch

## 💡 Các tính năng chính

1. **Tokenization thông minh**: Sử dụng spaCy cho cả tiếng Anh và Pháp
2. **Vocabulary management**: Xây dựng và quản lý từ vựng tự động
3. **Batch processing**: Xử lý dữ liệu theo batch với padding
4. **Teacher forcing**: Kỹ thuật huấn luyện hiệu quả
5. **BLEU evaluation**: Đánh giá chất lượng dịch tự động
6. **Attention mechanism**: Cơ chế chú ý để cải thiện hiệu suất
7. **Visualization**: Hiển thị loss curves và attention weights

## 🔍 Ví dụ dịch

```
Input (EN):  A man in a blue shirt is standing on a ladder.
Output (FR): Un homme en chemise bleue est debout sur une échelle.
```

```
Input (EN):  Two young girls are playing in the park.
Output (FR): Deux jeunes filles jouent dans le parc.
```

## 📈 Hướng phát triển

- [ ] Thử nghiệm với Transformer architecture
- [ ] Tăng kích thước dataset
- [ ] Thêm beam search để cải thiện inference
- [ ] Triển khai web app demo
- [ ] Fine-tuning với pre-trained models (mBERT, mT5)
- [ ] Thêm các ngôn ngữ khác

## 🐛 Xử lý lỗi thường gặp

### Lỗi tải dữ liệu
Nếu không tải được Multi30K tự động, notebook sẽ tạo sample dataset để test. Để tải manual:
1. Truy cập: https://github.com/multi30k/dataset/tree/master/data/task1/raw
2. Tải các file .gz
3. Giải nén và đặt vào thư mục `data/`

### Lỗi memory
Nếu gặp lỗi out of memory:
- Giảm batch_size
- Giảm embedding_dim hoặc hidden_dim
- Sử dụng gradient accumulation

### Lỗi CUDA
Nếu không có GPU, mô hình sẽ tự động chạy trên CPU (chậm hơn).

## 📚 Tài liệu tham khảo

1. [Sequence to Sequence Learning with Neural Networks](https://arxiv.org/abs/1409.3215)
2. [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)
3. [Multi30K Dataset](https://github.com/multi30k/dataset)
4. [PyTorch Documentation](https://pytorch.org/docs/)

## 👨‍💻 Tác giả

Dự án Machine Translation English to French

## 📄 License

Dự án này được tạo cho mục đích học tập và nghiên cứu.

## 🙏 Acknowledgments

- Multi30K dataset team
- PyTorch community
- spaCy developers

---

**Lưu ý**: Đây là dự án giáo dục nhằm hiểu rõ cơ chế hoạt động của dịch máy thần kinh. Để sử dụng trong production, nên sử dụng các mô hình pre-trained như MarianMT, mBART, hoặc các API dịch thuật chuyên nghiệp.

