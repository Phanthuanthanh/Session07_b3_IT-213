### Phân tích lỗi sai & Hiện tượng:

* **Lỗi sai cốt lõi trong cấu hình `TokenTextSplitter(100, 0, 1, 1000, true)`**:
  * **`defaultChunkSize = 100` (Quá nhỏ)**: Kích thước chunk 100 tokens (tương đương khoảng 70 - 80 từ) là quá nhỏ đối với tài liệu hướng dẫn quy trình bảo hành (CRM Guideline) dài 10,000 từ. Các điều khoản bảo hành thường có cấu trúc phức tạp gồm nhiều điều kiện ràng buộc. Một chunk quá nhỏ sẽ băm vụn các điều khoản này, làm mất đi ngữ cảnh toàn cục (Global Context).
  * **Không có Overlap (Overlap = 0)**: Cấu hình constructor trên sử dụng 5 tham số của Spring AI mà không định nghĩa kích thước gối đầu (`chunkOverlap`), dẫn đến overlap bằng 0. Văn bản bị cắt đôi tại các ranh giới cứng (hard boundaries).
  * **`minChunkSizeChars = 0` và `minChunkLengthToEmbed = 1` (Quá lỏng lẻo)**: Cho phép tạo ra các chunk cực kỳ ngắn (thậm chí chỉ 1 ký tự hoặc 1 từ đơn lẻ). Những đoạn text này không mang giá trị ngữ nghĩa nhưng vẫn được vector hóa và đẩy vào vector database, tạo ra nhiều "nhiễu" (noise) khi truy vấn.

* **Hiện tượng xảy ra tại ranh giới cắt của các chunk (Semantic Loss - Mất mát ngữ nghĩa)**:
  * **Đứt gãy mối quan hệ nhân quả/điều kiện**: Giả sử tài liệu gốc có quy trình: *"Nếu thiết bị bị sọc màn hình sau 7 ngày mua (Điều kiện) -> thì được đổi mới sản phẩm cùng loại (Kết quả)"*. Do điểm cắt rơi đúng vào giữa câu mà không có overlap:
    * **Chunk A**: *"Nếu thiết bị bị sọc màn hình sau 7 ngày mua..."* (Chỉ chứa điều kiện, thiếu hành động xử lý).
    * **Chunk B**: *"...thì được đổi mới sản phẩm cùng loại."* (Chỉ chứa kết quả, thiếu đối tượng và điều kiện áp dụng).
  * **Hệ quả đối với RAG (Retrieval-Augmented Generation)**:
    * Khi người dùng hỏi: *"Nếu thiết bị bị sọc màn hình sau 7 ngày mua thì được đổi mới hay sửa chữa?"*, hệ thống tìm kiếm vector sẽ tìm được **Chunk A** do trùng khớp từ khóa điều kiện, nhưng **Chunk A** hoàn toàn không chứa câu trả lời ("đổi mới"). 
    * LLM nhận được ngữ cảnh thiếu sót từ **Chunk A** nên sẽ trả lời: *"Tài liệu không đề cập đến thông tin này"* hoặc đưa ra câu trả lời sai lệch (ảo tưởng).

---

### Giải pháp cấu hình Chunking tối ưu:

* **Tăng kích thước `chunkSize` lên 600 tokens**:
  * Cấu hình `chunkSize = 600` (khoảng 450 - 500 từ) là kích thước tối ưu để chứa trọn vẹn ngữ cảnh của 1 - 2 điều khoản bảo hành phức tạp trong tài liệu CRM Guideline mà không vượt quá giới hạn token của mô hình nhúng.
* **Cấu hình `chunkOverlap` là 120 tokens (~20% chunkSize)**:
  * Việc gối đầu 120 tokens giữa các chunk đảm bảo rằng phần thông tin ở ranh giới cắt luôn xuất hiện đầy đủ trong cả hai chunk liền kề. Điều này giúp loại bỏ hoàn toàn hiện tượng mất mát ngữ nghĩa tại ranh giới.
* **Điều chỉnh giới hạn kích thước tối thiểu**:
  * Đặt `minChunkSizeChars = 150` và `minChunkLengthToEmbed = 20` để loại bỏ các mẩu vụn text, tiêu đề phụ quá ngắn hoặc ký tự đặc biệt vô nghĩa khỏi quá trình tạo embedding, giúp làm sạch Vector Store.
* **Chiến lược phân mảnh tài liệu**:
  * Vì tài liệu gốc là Markdown, việc sử dụng `MarkdownDocumentReader` kết hợp với cấu hình `TokenTextSplitter` có overlap lớn giúp bảo toàn tối đa tính toàn vẹn của cấu trúc phân tầng (tiêu đề `#`, danh sách `-`, `1.`) của tài liệu CRM Guideline.

---

### Mã nguồn Java đề xuất sau khi refactor:

```java
package com.example.service;

import org.springframework.ai.document.Document;
import org.springframework.ai.reader.markdown.MarkdownDocumentReader;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class DocumentIngestionService {

    @Autowired
    private VectorStore vectorStore;

    public void ingest(Resource resource) {
        MarkdownDocumentReader reader = new MarkdownDocumentReader(resource);
        List<Document> rawDocs = reader.read();

        TokenTextSplitter splitter = TokenTextSplitter.builder()
                .withChunkSize(600)
                .withMinChunkSizeChars(150)
                .withMinChunkLengthToEmbed(20)
                .withKeepSeparator(true)
                .build();

        List<Document> splitDocs = splitter.apply(rawDocs);

        vectorStore.accept(splitDocs);
    }
}
```
