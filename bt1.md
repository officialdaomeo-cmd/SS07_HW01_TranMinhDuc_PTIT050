## Đáp án lựa chọn: **Phương án B**

Phương án tối ưu nhất là **phương án B**, vì prompt này mô tả đầy đủ yêu cầu kỹ thuật để AI sinh mã nguồn Java chính xác, an toàn và phù hợp với bài toán thực tế.

## 1. Vì sao phương án B tối ưu nhất?

Phương án B có đầy đủ **4 cấu phần kỹ thuật bắt buộc** của một prompt sinh mã nguồn chuyên nghiệp:

### 1. Input — Dữ liệu đầu vào

Prompt đã mô tả rõ đầu vào là **chuỗi XML giao dịch**, trong đó mỗi giao dịch gồm các thẻ:

```xml
<id>
<amount>
<status>
```

Điều này giúp AI hiểu chính xác cấu trúc dữ liệu cần phân tích, thay vì tự suy đoán định dạng đầu vào.

### 2. Processing Logic — Logic xử lý

Prompt chỉ rõ các quy tắc xử lý nghiệp vụ:

* Phân tích cú pháp XML bằng thư viện tích hợp sẵn của Java.
* Kiểm tra `amount > 0`.
* Kiểm tra `id` không được `null` hoặc rỗng.
* Nếu dữ liệu không hợp lệ thì ném `InvalidTransactionException`.
* Nếu XML lỗi định dạng thì phải bắt và xử lý ngoại lệ an toàn.

Nhờ đó, AI không chỉ viết code đọc XML, mà còn biết cách xử lý lỗi biên và lỗi parsing.

### 3. Output — Dữ liệu đầu ra

Prompt xác định rõ kiểu trả về là:

```java
List<TransactionDTO>
```

Đồng thời yêu cầu định nghĩa `TransactionDTO` là Java record gồm:

```java
String id, double amount, String status
```

Điều này giúp AI sinh đúng kiểu dữ liệu, đúng cấu trúc object và không tự tạo class sai yêu cầu.

### 4. Language/Technology — Ngôn ngữ/Công nghệ

Prompt chỉ định rõ:

* Sử dụng **Java 17**.
* Sử dụng thư viện XML tích hợp sẵn như DOM hoặc SAX Parser.
* Không phụ thuộc vào framework ngoài.

Điều này giúp code sinh ra phù hợp với môi trường thực tế và dễ chạy độc lập.

## 2. Vai trò của Dry-run CoT trong phương án B

Phương án B còn yêu cầu AI thực hiện **Dry-run CoT** trước khi viết code. Đây là điểm mạnh rất quan trọng.

AI phải:

1. Phác thảo thuật toán bằng mã giả.
2. Chạy thử bằng tay với dữ liệu XML lỗi, ví dụ thiếu thẻ đóng `</id>`.
3. Sau đó mới sinh mã Java hoàn chỉnh.

Cách này giúp AI suy nghĩ trước về luồng xử lý lỗi. Ví dụ, nếu XML bị thiếu thẻ đóng, parser sẽ ném lỗi như `SAXException`. Khi đã phân tích trước tình huống này, AI sẽ có xu hướng viết code có `try-catch` đầy đủ hơn, tránh sinh code chỉ chạy được với dữ liệu XML “đẹp”.

## 3. Lý do loại trừ phương án A

Phương án A:

```text
"Viết hộ tôi một hàm Java đọc chuỗi XML giao dịch và trả về danh sách TransactionDTO. Hãy bắt các lỗi dữ liệu."
```

Phương án này quá chung chung và thiếu nhiều thông tin quan trọng.

Nhược điểm:

* Không nói rõ phiên bản Java.
* Không mô tả cấu trúc XML.
* Không định nghĩa rõ `TransactionDTO` gồm những trường nào.
* Không chỉ rõ điều kiện biên: `amount > 0`, `id` không rỗng.
* Không chỉ định loại exception cần ném.
* Không yêu cầu xử lý lỗi XML parsing.
* Không có Dry-run CoT để kiểm tra logic trước khi sinh code.

Vì vậy, AI có thể sinh ra code đơn giản, thiếu kiểm tra lỗi, dễ bị crash khi gặp XML sai định dạng hoặc dữ liệu thiếu.

## 4. Lý do loại trừ phương án C

Phương án C:

```text
"Hãy viết một class Java sử dụng Java Stream API song song và Spring XML Reader để đọc chuỗi XML giao dịch với hiệu năng cực cao, bỏ qua các dòng lỗi và lưu thẳng vào database."
```

Phương án này không phù hợp với đề bài.

Nhược điểm:

* Tự ý yêu cầu dùng Spring XML Reader, trong khi đề bài chỉ yêu cầu Java 17.
* Tự ý lưu dữ liệu vào database, làm vượt phạm vi yêu cầu.
* Yêu cầu dùng Stream song song cho XML parsing là không cần thiết và có thể gây phức tạp.
* Nói “bỏ qua các dòng lỗi” là sai yêu cầu, vì đề bài yêu cầu ném `InvalidTransactionException` khi giao dịch không hợp lệ.
* Không tập trung vào kiểm duyệt dữ liệu biên.
* Dễ khiến AI sinh code phức tạp, khó kiểm soát và sai nghiệp vụ.

Vì vậy, phương án C có nguy cơ làm AI tối ưu sai hướng, ưu tiên hiệu năng giả tạo thay vì tính đúng đắn và an toàn.

## 5. Mã nguồn Java hoàn chỉnh dựa trên phương án B

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;

import javax.xml.XMLConstants;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;

public class TransactionXmlParser {

    public record TransactionDTO(String id, double amount, String status) {
    }

    public static class InvalidTransactionException extends RuntimeException {
        public InvalidTransactionException(String message) {
            super(message);
        }

        public InvalidTransactionException(String message, Throwable cause) {
            super(message, cause);
        }
    }

    public static List<TransactionDTO> parseTransactions(String xmlData) {
        if (xmlData == null || xmlData.isBlank()) {
            throw new InvalidTransactionException("XML data must not be null or blank");
        }

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();

            // Cấu hình an toàn để hạn chế rủi ro XXE khi parse XML
            factory.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true);
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            factory.setExpandEntityReferences(false);

            DocumentBuilder builder = factory.newDocumentBuilder();

            Document document = builder.parse(
                    new ByteArrayInputStream(xmlData.getBytes(StandardCharsets.UTF_8))
            );

            document.getDocumentElement().normalize();

            NodeList transactionNodes = document.getElementsByTagName("transaction");
            List<TransactionDTO> result = new ArrayList<>();

            for (int i = 0; i < transactionNodes.getLength(); i++) {
                Node node = transactionNodes.item(i);

                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element transactionElement = (Element) node;

                    String id = getTagValue(transactionElement, "id");
                    String amountText = getTagValue(transactionElement, "amount");
                    String status = getTagValue(transactionElement, "status");

                    if (id == null || id.isBlank()) {
                        throw new InvalidTransactionException("Transaction id must not be null or blank");
                    }

                    double amount;
                    try {
                        amount = Double.parseDouble(amountText);
                    } catch (NumberFormatException e) {
                        throw new InvalidTransactionException(
                                "Invalid amount format for transaction id: " + id,
                                e
                        );
                    }

                    if (amount <= 0) {
                        throw new InvalidTransactionException(
                                "Transaction amount must be greater than 0 for transaction id: " + id
                        );
                    }

                    result.add(new TransactionDTO(id, amount, status));
                }
            }

            return result;

        } catch (ParserConfigurationException e) {
            throw new InvalidTransactionException("XML parser configuration error", e);
        } catch (SAXException e) {
            throw new InvalidTransactionException("Invalid XML format", e);
        } catch (IOException e) {
            throw new InvalidTransactionException("Error reading XML data", e);
        }
    }

    private static String getTagValue(Element parent, String tagName) {
        NodeList nodeList = parent.getElementsByTagName(tagName);

        if (nodeList.getLength() == 0) {
            return null;
        }

        Node node = nodeList.item(0);

        if (node == null || node.getTextContent() == null) {
            return null;
        }

        return node.getTextContent().trim();
    }
}
```

## 6. Kết luận

Phương án B là lựa chọn tốt nhất vì nó đầy đủ **Input, Processing Logic, Output, Language/Technology** và có thêm **Dry-run CoT** để AI phân tích lỗi trước khi viết code. Đây là cách đặt prompt phù hợp nhất khi cần sinh mã nguồn Java xử lý dữ liệu XML trong môi trường thực tế, nơi dữ liệu đầu vào có thể bị sai định dạng hoặc vi phạm điều kiện nghiệp vụ.
