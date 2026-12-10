---
categories:
- Java Development
date: '2026-12-10'
description: Tìm hiểu cách thêm sticky note PDF trong Java bằng GroupDocs.Annotation.
  Hướng dẫn từng bước này bao gồm tích hợp Spring Boot, cấp phép và các thực tiễn
  tốt nhất.
images:
- /java/annotation-management/java-pdf-annotation-groupdocs-java/og-image.png
keywords:
- pdf annotation spring boot
- add sticky note pdf
- GroupDocs Annotation Java
- Java PDF annotation
- sticky note annotation
lastmod: '2026-12-10'
linktitle: Hướng dẫn PDF Annotation Java
og_description: Tìm hiểu cách thêm sticky note PDF annotation trong Spring Boot bằng
  GroupDocs Annotation cho Java. Hướng dẫn từng bước bao gồm cài đặt, cấp phép và
  mẹo tối ưu hiệu năng.
og_image_alt: Developer guide showing how to add sticky note PDF annotations in Java
  with GroupDocs
og_title: Cách thêm sticky note PDF annotation trong Spring Boot với GroupDocs
schemas:
- author: GroupDocs
  dateModified: '2026-12-10'
  description: Learn how to add sticky note pdf in Java using GroupDocs.Annotation.
    This step‑by‑step guide covers Spring Boot integration, licensing, and best practices.
  headline: How to add sticky note pdf in Java with GroupDocs Annotation
  type: TechArticle
- description: Learn how to add sticky note pdf in Java using GroupDocs.Annotation.
    This step‑by‑step guide covers Spring Boot integration, licensing, and best practices.
  name: How to add sticky note pdf in Java with GroupDocs Annotation
  steps:
  - name: import the essential classes
    text: The `Annotator` class is the core class in GroupDocs.Annotation that loads,
      modifies, and saves PDF files. The `StickyNoteAnnotation` class models a sticky‑note
      comment that can be placed on a PDF page. The `Rectangle` class defines the
      position and size of an annotation on the page.
  - name: create interactive replies (optional)
    text: The `Comment` class represents a textual reply attached to an annotation.
      You can attach a reply thread to a sticky note by creating a `Comment` object
      and linking it to the annotation.
  - name: configure file paths
    text: Define the input PDF path and the output location where the annotated file
      will be saved.
  - name: create and configure the sticky‑note annotation
    text: Set the page index (zero‑based), rectangle coordinates, author name, and
      the note text.
  - name: save and verify
    text: Call `annotator.save()` to write the changes. The try‑with‑resources block
      guarantees that all native resources are released, which is essential for high‑throughput
      services.
  type: HowTo
- questions:
  - answer: Absolutely. You can combine sticky notes, highlights, stamps, and links
      in a single document by creating each annotation object before calling `save()`.
    question: Can I add multiple types of annotations to the same PDF?
  - answer: The API automatically adjusts for portrait and landscape pages. Retrieve
      the page dimensions via `annotator.getPageInfo(pageIndex)` and calculate rectangle
      coordinates accordingly.
    question: How do I handle PDFs with different page orientations?
  - answer: There is no hard limit imposed by the API, but practical performance considerations
      suggest keeping the total annotation count below a few thousand per file. For
      massive annotation sets, consider paginating or lazy‑loading annotations on
      demand.
    question: Is there a limit to the number of sticky notes per document?
  - answer: Yes. Use `annotator.getAnnotations()` to retrieve, modify the `Comment`
      property, or call `annotator.delete(annotationId)` to remove an annotation.
    question: Can users edit or delete existing sticky notes?
  - answer: The API respects password protection and editing restrictions. Provide
      the document password when constructing the `Annotator`; otherwise, the library
      will refuse to modify the file.
    question: How does GroupDocs.Annotation handle PDF security features?
  type: FAQPage
tags:
- pdf-annotation
- groupdocs
- java-tutorial
- document-processing
- sticky note pdf
title: Cách thêm sticky note PDF annotation trong Spring Boot
type: docs
url: /vi/java/annotation-management/java-pdf-annotation-groupdocs-java/
weight: 1
---

# Cách thêm chú thích ghi chú dính PDF trong Spring Boot

Nếu bạn cần **thêm chú thích ghi chú dính PDF** một cách lập trình trong một ứng dụng Spring Boot, bạn đã đến đúng nơi. Cho dù bạn đang xây dựng hệ thống đánh giá tài liệu, nền tảng e‑learning, hay công cụ quy trình làm việc hợp tác, việc thêm chú thích ghi chú dính vào PDF sẽ cải thiện đáng kể sự tương tác của người dùng và tăng tốc vòng phản hồi. GroupDocs.Annotation for Java cung cấp một API cấp doanh nghiệp xử lý các tiêu chuẩn PDF, bảo mật và hiển thị để bạn có thể tập trung vào logic nghiệp vụ.

## Câu trả lời nhanh
- **Thư viện nào cho phép tôi thêm ghi chú dính PDF trong Java?** GroupDocs.Annotation for Java.  
- **Tôi có cần giấy phép cho môi trường production không?** Có, cần một giấy phép GroupDocs hợp lệ cho các triển khai thực tế.  
- **Phiên bản Java nào được khuyến nghị?** Java 11 hoặc cao hơn để đạt hiệu suất tối ưu.  
- **Tôi có thể thêm nhiều loại chú thích trong một PDF không?** Chắc chắn – area, text, highlight, stamp, sticky note và hơn nữa.  
- **Xử lý hàng loạt có được hỗ trợ không?** Có, API cung cấp khả năng chú thích hàng loạt cho các bộ tài liệu lớn.

## Ghi chú dính PDF là gì?
`Sticky note` là một loại chú thích PDF cho phép bạn gắn một bình luận dạng tự do vào bất kỳ vị trí nào trên trang. Thêm chú thích ghi chú dính PDF trong Java có nghĩa là sử dụng GroupDocs.Annotation để tạo và nhúng bình luận đó một cách lập trình trực tiếp vào tệp PDF, giữ lại nó trên mọi trình xem.

## Tại sao nên sử dụng GroupDocs.Annotation để thêm ghi chú dính PDF?
GroupDocs.Annotation xử lý **hơn 50 định dạng đầu vào và đầu ra** và có thể làm việc với các PDF lên tới **500 MB** mà không cần tải toàn bộ tệp vào bộ nhớ. Nó chạy trên các JVM của Windows, Linux và macOS, cung cấp **99,9 % thời gian hoạt động** trong các triển khai doanh nghiệp, và hỗ trợ **môi trường đa thuê** xử lý hàng triệu trang mỗi tháng.

## Yêu cầu trước và thiết lập môi trường

### Thư viện và phụ thuộc cần thiết
Đầu tiên, thêm GroupDocs.Annotation vào dự án của bạn. Nếu bạn sử dụng Maven (công cụ xây dựng phổ biến nhất cho Java), chèn đoạn sau vào file `pom.xml` của bạn:

```xml
<repositories>
   <repository>
      <id>repository.groupdocs.com</id>
      <name>GroupDocs Repository</name>
      <url>https://releases.groupdocs.com/annotation/java/</url>
   </repository>
</repositories>
<dependencies>
   <dependency>
      <groupId>com.groupdocs</groupId>
      <artifactId>groupdocs-annotation</artifactId>
      <version>25.2</version>
   </dependency>
</dependencies>
```

**Mẹo chuyên nghiệp**: Luôn kiểm tra bạn đang sử dụng phiên bản ổn định mới nhất. Phiên bản 25.2 mang lại **tăng tốc 30 %** cho chú thích hàng loạt và hỗ trợ PDF lên tới **500 MB** mà không cần tải toàn bộ tệp vào bộ nhớ.

### Yêu cầu cơ bản cho môi trường phát triển
- **Java 11+** (Java 8 vẫn hoạt động, nhưng 11+ cho hiệu suất thu gom rác tốt hơn)  
- **IDE bạn chọn** – IntelliJ IDEA, Eclipse, hoặc VS Code  
- **Maven hoặc Gradle** để quản lý phụ thuộc  
- **Các tệp PDF mẫu** để thử nghiệm – chúng tôi sẽ trình bày cách xử lý các kích thước và hướng trang khác nhau  

### Những lỗi thường gặp khi thiết lập cần tránh
1. **Chưa thêm repository** – bạn phải thêm repository Maven của GroupDocs; nếu không, phụ thuộc sẽ không được giải quyết.  
2. **Xung đột phiên bản** – tránh trộn lẫn các thư viện GroupDocs khác nhau; giữ tất cả thành phần trên cùng một dòng phiên bản.  
3. **Nhầm lẫn giấy phép** – phát triển có thể chạy mà không cần giấy phép, nhưng production yêu cầu một tệp giấy phép hợp lệ hoặc khóa cloud.  

## Bắt đầu với GroupDocs.Annotation

### Quy trình thiết lập ban đầu
Cài đặt thư viện rất đơn giản, nhưng hãy tuân theo các thực hành tốt nhất sau để tránh rắc rối trong tương lai:

**1. Cài đặt Maven** – thêm repository và phụ thuộc như đã trình bày ở trên. Maven sẽ tự động tải về tất cả các JAR cần thiết.  

**2. Quản lý giấy phép** – bạn có ba lựa chọn:
- **Dùng thử miễn phí** – hoàn hảo cho việc đánh giá và học tập (lấy của bạn tại [GroupDocs](https://purchase.groupdocs.com/buy))  
- **Giấy phép tạm thời** – lý tưởng cho phát triển và thử nghiệm ([yêu cầu giấy phép tạm thời](https://purchase.groupdocs.com/temporary-license/))  
- **Giấy phép production** – bắt buộc cho các ứng dụng thực tế  

**3. Khởi tạo dự án** – sau khi các phụ thuộc được giải quyết, bạn có thể bắt đầu sử dụng API ngay lập tức. Không cần tệp cấu hình XML.  

### Hiểu kiến trúc API
API GroupDocs.Annotation tuân theo một thiết kế sạch sẽ và trực quan:

- **Annotator** – điểm vào chính để làm việc với tài liệu.  
- **Annotation models** – các đối tượng đại diện cho mỗi loại chú thích (area, text, sticky note, v.v.).  
- **Configuration options** – tùy chỉnh giao diện, hành vi và cài đặt đầu ra.  

## Làm thế nào để thêm ghi chú dính PDF trong Java?
Lớp `Annotator` là điểm vào chính để tải và chỉnh sửa tài liệu PDF. Tải PDF của bạn bằng `new Annotator("sample.pdf")`, tạo một đối tượng `StickyNoteAnnotation`, đặt số trang, vị trí và nội dung bình luận, sau đó gọi `annotator.add(stickyNote)` và cuối cùng `annotator.save("output.pdf")`. Quy trình này thêm chú thích ghi chú dính chỉ trong vài dòng mã và đảm bảo tệp được đóng đúng cách.

### Hướng dẫn triển khai từng bước

#### Bước 1: nhập các lớp cần thiết
`Annotator` là lớp cốt lõi trong GroupDocs.Annotation để tải, chỉnh sửa và lưu các tệp PDF. Lớp `StickyNoteAnnotation` mô hình một bình luận ghi chú dính có thể đặt trên một trang PDF. Lớp `Rectangle` định nghĩa vị trí và kích thước của một chú thích trên trang.  

```java
import com.groupdocs.annotation.Annotator;
import com.groupdocs.annotation.models.Rectangle;
import com.groupdocs.annotation.models.Reply;
import com.groupdocs.annotation.models.annotationmodels.AreaAnnotation;
import com.groupdocs.annotation.models.PenStyle;
```

#### Bước 2: tạo phản hồi tương tác (tùy chọn)
Lớp `Comment` đại diện cho một phản hồi bằng văn bản gắn vào một chú thích. Bạn có thể gắn một chuỗi trả lời vào ghi chú dính bằng cách tạo một đối tượng `Comment` và liên kết nó với chú thích.  

```java
Reply reply1 = new Reply();
reply1.setComment("First comment");
reply1.setRepliedOn(Calendar.getInstance().getTime());

Reply reply2 = new Reply();
reply2.setComment("Second comment");
reply2.setRepliedOn(Calendar.getInstance().getTime());

java.util.List<Reply> replies = new ArrayList<>();
replies.add(reply1);
replies.add(reply2);
```

#### Bước 3: cấu hình đường dẫn tệp
Xác định đường dẫn PDF đầu vào và vị trí đầu ra nơi tệp đã chú thích sẽ được lưu.  

```java
String outputPath = YOUR_OUTPUT_DIRECTORY + "/AnnotatedOutput.pdf";
```

#### Bước 4: tạo và cấu hình chú thích ghi chú dính
Đặt chỉ mục trang (bắt đầu từ 0), tọa độ hình chữ nhật, tên tác giả và nội dung ghi chú.  

```java
try (final Annotator annotator = new Annotator(YOUR_DOCUMENT_DIRECTORY + "/InputDocument.pdf")) {
    AreaAnnotation area = new AreaAnnotation();
    area.setBackgroundColor(65535); // Yellow background color
    area.setBox(new Rectangle(100, 100, 100, 100)); // Position and size
    area.setCreatedOn(Calendar.getInstance().getTime()); // Creation time
    area.setMessage("This is an area annotation"); // Annotation message
    area.setOpacity(0.7); // Opacity for visibility
    area.setPageNumber(0); // Page number (starting from 0)
    area.setPenColor(65535); // Yellow pen color
    area.setPenStyle(PenStyle.DOT); // Pen style as DOTS
    area.setPenWidth((byte) 3); // Border width
    area.setReplies(replies); // Attach replies to the annotation

    annotator.add(area);
    
    annotator.save(outputPath);
}
```

#### Bước 5: lưu và xác minh
Gọi `annotator.save()` để ghi các thay đổi. Khối try‑with‑resources đảm bảo tất cả tài nguyên gốc được giải phóng, điều này rất quan trọng cho các dịch vụ có lưu lượng cao.

## Tại sao điều này quan trọng
Việc thêm ghi chú dính một cách lập trình tự động hoá các vòng đánh giá, thực thi tuân thủ và mang lại trải nghiệm hợp tác phong phú hơn mà không cần chỉnh sửa PDF thủ công. Trong các doanh nghiệp lớn, điều này tương đương với **tốc độ xử lý nhanh hơn tới 40 %**, giảm lỗi con người và tăng năng suất có thể đo lường được.

## Các trường hợp sử dụng phổ biến cho chú thích PDF
- **Đánh giá hợp đồng pháp lý** – làm nổi bật các điều khoản, gắn bình luận và theo dõi thay đổi.  
- **Nội dung giáo dục** – giảng viên chú thích PDF bài giảng và chia sẻ phản hồi ngay lập tức.  
- **Kiểm toán tài chính** – kiểm toán viên đánh dấu các sai lệch trực tiếp trong báo cáo.  
- **Bản vẽ kỹ thuật** – kỹ sư xác định vấn đề thiết kế trên sơ đồ.  

## Cách sử dụng chú thích PDF với Spring Boot
Nếu bạn đang xây dựng một microservice Spring Boot, bao gồm cùng một phụ thuộc Maven, mở một endpoint REST nhận tệp PDF multipart, tiêm một bean `Annotator`, và gọi quy trình ghi chú dính trong controller. Mẫu này cho phép bạn mở rộng dịch vụ chú thích trên nhiều container và điều phối chúng bằng Kubernetes.

## Các thách thức triển khai phổ biến và giải pháp

### Hướng dẫn khắc phục sự cố
- **Vấn đề 1: lỗi “Cannot find symbol”** – đảm bảo repository GroupDocs đã được thêm đúng vào `pom.xml`.  
- **Vấn đề 2: Chú thích không hiển thị** – kiểm tra chỉ mục trang (bắt đầu từ 0) và tọa độ hình chữ nhật nằm trong giới hạn trang.  
- **Vấn đề 3: Vấn đề bộ nhớ với PDF lớn** – xử lý tài liệu theo lô và luôn sử dụng try‑with‑resources để giải phóng `Annotator`.  
- **Vấn đề 4: Lỗi giấy phép trong production** – đặt tệp giấy phép ở vị trí có thể truy cập được bởi runtime hoặc cấu hình khóa giấy phép cloud.  

### Mẹo tối ưu hiệu năng
1. Sử dụng try‑with‑resources cho mỗi instance của `Annotator`.  
2. Xử lý PDF lớn theo các phạm vi trang nhỏ hơn.  
3. Lưu vào cache các đối tượng `AnnotationOptions` có thể tái sử dụng.  
4. Giám sát việc sử dụng heap trong các thao tác bulk và điều chỉnh bộ thu gom rác của JVM cho phù hợp.  

## Ứng dụng thực tế và các trường hợp sử dụng

### Hệ thống đánh giá tài liệu
- **Pháp lý** – làm nổi bật các điều khoản, thêm ghi chú dính và duy trì nhật ký kiểm toán.  
- **Tài liệu kỹ thuật** – đánh dấu các thông số kỹ thuật và nhúng ghi chú triển khai.  
- **Báo cáo tài chính** – kiểm toán viên chú thích các phát hiện và giữ lịch sử có thể tìm kiếm.  

**Mẹo triển khai**: Lưu trữ siêu dữ liệu chú thích trong cơ sở dữ liệu quan hệ để hỗ trợ phiên bản và truy vấn lịch sử.

### Nền tảng giáo dục
- **Sách giáo trình tương tác** – sinh viên thêm ghi chú dính cá nhân cho hướng dẫn học tập.  
- **Phản hồi bài tập** – giáo viên cung cấp bình luận từng dòng trực tiếp trên bản nộp.  
- **Học tập hợp tác** – nhóm học tập chia sẻ PDF đã chú thích trong kho chung.  

**Thực hành tốt**: Sử dụng các lớp chú thích riêng cho mỗi người dùng để ghi chú cá nhân được giữ riêng tư.

### Tự động hoá quy trình kinh doanh
- **Quản lý hợp đồng** – tự động làm nổi bật các điều khoản và ngày quan trọng.  
- **Tài liệu tuân thủ** – đánh dấu các điểm kiểm tra quy định và đính kèm bằng chứng.  
- **Tài liệu dự án** – theo dõi các mốc và nhiệm vụ hành động một cách trực quan trên sơ đồ.  

### Chiến lược tích hợp
- **Ứng dụng web** – nhúng GroupDocs.Annotation trong các dịch vụ Spring Boot.  
- **Ứng dụng desktop** – tích hợp với JavaFX hoặc Swing để chú thích offline.  
- **Microservices** – cung cấp chức năng chú thích qua API REST cho các hệ thống khác.  

## Các tùy chọn cấu hình nâng cao

### Tùy chỉnh giao diện chú thích
- **Bảng màu** – khớp với bảng màu công ty của bạn bằng cách đặt giá trị RGB.  
- **Kiểu chữ** – kiểm soát họ phông, kích thước và kiểu cho văn bản ghi chú dính.  
- **Hiệu ứng hình ảnh** – thêm bóng đổ hoặc nền bán trong suốt để nhấn mạnh.  

### Các loại chú thích ngoài ghi chú dính
GroupDocs.Annotation cũng hỗ trợ:  

- **Chú thích văn bản** – bình luận và đề xuất nội tuyến.  
- **Chú thích tô sáng** – tô sáng văn bản truyền thống.  
- **Chú thích dấu** – quy trình phê duyệt và theo dõi trạng thái.  
- **Chú thích liên kết** – tham chiếu và điều hướng tương tác.  

### Khả năng xử lý hàng loạt
- Áp dụng mẫu ghi chú dính cho toàn bộ thư viện PDF.  
- Tạo báo cáo tóm tắt về tất cả các chú thích đã thêm.  
- Lưu trữ dữ liệu chú thích trong chỉ mục có thể tìm kiếm để phân tích.  

## Các cân nhắc khi triển khai sản xuất

### Kế hoạch mở rộng quy mô
- **Kiểm tra tải** – mô phỏng kích thước tài liệu thực tế và người dùng đồng thời.  
- **Giám sát tài nguyên** – theo dõi CPU, bộ nhớ và I/O trong tải cao nhất.  
- **Chiến lược cache** – lưu PDF thường truy cập trong bộ nhớ hoặc cache phân tán.  
- **Tích hợp cơ sở dữ liệu** – lưu trữ siêu dữ liệu chú thích cho báo cáo và nhật ký kiểm toán.  

### Các thực hành bảo mật tốt nhất
- **Xác thực đầu vào** – làm sạch nội dung chú thích do người dùng cung cấp để ngăn chặn tấn công injection.  
- **Kiểm soát truy cập** – thực thi xác thực dựa trên vai trò cho việc tạo, chỉnh sửa và xóa chú thích.  
- **Ghi nhật ký kiểm toán** – ghi lại mọi thao tác chú thích kèm thời gian và ID người dùng.  
- **Mã hoá dữ liệu** – bảo vệ payload chú thích khi truyền (TLS) và khi lưu (AES‑256).  

## Câu hỏi thường gặp

**Q: Tôi có thể thêm nhiều loại chú thích vào cùng một PDF không?**  
A: Chắc chắn. Bạn có thể kết hợp ghi chú dính, tô sáng, dấu và liên kết trong một tài liệu bằng cách tạo mỗi đối tượng chú thích trước khi gọi `save()`.

**Q: Làm thế nào để xử lý PDF với các hướng trang khác nhau?**  
A: API tự động điều chỉnh cho các trang dọc và ngang. Lấy kích thước trang qua `annotator.getPageInfo(pageIndex)` và tính toán tọa độ hình chữ nhật tương ứng.

**Q: Có giới hạn số lượng ghi chú dính trên mỗi tài liệu không?**  
A: API không đặt giới hạn cứng, nhưng cân nhắc về hiệu năng thực tế đề nghị giữ tổng số chú thích dưới vài nghìn cho mỗi tệp. Đối với bộ chú thích lớn, hãy xem xét phân trang hoặc tải chậm chú thích khi cần.

**Q: Người dùng có thể chỉnh sửa hoặc xóa ghi chú dính hiện có không?**  
A: Có. Sử dụng `annotator.getAnnotations()` để lấy, sửa thuộc tính `Comment`, hoặc gọi `annotator.delete(annotationId)` để xóa một chú thích.

**Q: GroupDocs.Annotation xử lý các tính năng bảo mật PDF như thế nào?**  
A: API tôn trọng bảo vệ bằng mật khẩu và các hạn chế chỉnh sửa. Cung cấp mật khẩu tài liệu khi khởi tạo `Annotator`; nếu không, thư viện sẽ từ chối chỉnh sửa tệp.

**Q: Tôi có thể xuất PDF đã chú thích sang các định dạng khác không?**  
A: GroupDocs.Annotation có thể xuất sang DOCX, PPTX và các định dạng ảnh phổ biến, giữ nguyên giao diện và siêu dữ liệu của chú thích.

## Tài nguyên
- [GroupDocs Annotation Documentation](https://docs.groupdocs.com/annotation/java/)  
- [GroupDocs API Reference](https://reference.groupdocs.com/annotation/java/)  
- [Download GroupDocs.Annotation for Java](https://downloads.groupdocs.com/annotation/java/)  

**Cập nhật lần cuối:** 2026-12-10  
**Kiểm thử với:** GroupDocs.Annotation 25.2 for Java  
**Tác giả:** GroupDocs

## Các hướng dẫn liên quan
- [Add Text Field PDF in Java – GroupDocs.Annotation Guide](/annotation/java/form-field-annotations/)  
- [How to add arrow to pdf with Java – Complete Tutorial & Best Practices](/annotation/java/graphical-annotations/add-arrow-annotations-java-groupdocs/)  
- [Load PDF Java with GroupDocs Annotation: Document Loading Guide](/annotation/java/document-loading/)