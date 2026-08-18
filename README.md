# BÀI 4: Tích hợp - Thiết kế ChatMemory bền vững (Persistent Memory) cho Booking Agent

## 1. Giải pháp thiết kế và phân tách phiên chat

**Vấn đề của InMemoryChatMemory trên môi trường phân tán:**
Trong môi trường Kubernetes chạy nhiều Pod (bản sao ứng dụng), mỗi khi Load Balancer điều phối yêu cầu của người dùng tới một Pod khác, bộ nhớ RAM (nơi chứa InMemoryChatMemory) của Pod đó không chứa dữ liệu lịch sử từ các Pod khác. Điều này gây ra tình trạng mất ngữ cảnh hội thoại. Hơn nữa, RAM sẽ bị giải phóng hoàn toàn mỗi khi hệ thống khởi động lại, dẫn đến mất dữ liệu diện rộng.

**Giải pháp Persistent Chat Memory:**
1. **Lưu trữ tập trung (Centralized Storage):** Thay thế `InMemoryChatMemory` bằng `JdbcChatMemory`. Toàn bộ dữ liệu hội thoại sẽ được ghi trực tiếp vào một cơ sở dữ liệu quan hệ (MySQL). Tất cả các Pod (Container) đều kết nối đến chung một Database này để đọc và ghi lịch sử hội thoại.
2. **Quản lý Phiên (Session Management) bằng Conversation ID:** Để hệ thống có thể phân biệt lịch sử của khách hàng A và khách hàng B, chúng ta cần một định danh duy nhất (UUID). Định danh này đóng vai trò như Session ID, được gửi kèm trong mỗi luồng chat. Dựa vào mã này, `JdbcChatMemory` sẽ truy vấn Database để bóc tách chính xác lịch sử của riêng khách hàng đó.
3. **Phòng thủ sinh mã động:** Nếu khách hàng lần đầu nhắn tin (chưa có ID), API sẽ tự sinh một UUID mới và trả về cho ứng dụng Client (Web/App/Frontend). Client có trách nhiệm lưu trữ mã này và gửi kèm trong các lần chat tiếp theo.

## 2. Mã nguồn Java cấu hình và Controller

### Lớp cấu hình DatabaseChatMemoryConfig

```java
package com.rhotels.config;

import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.jdbc.JdbcChatMemory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

@Configuration
public class DatabaseChatMemoryConfig {

    /**
     * Khởi tạo bean ChatMemory sử dụng lưu trữ JDBC thay vì InMemory.
     * Spring AI sẽ tự động sử dụng JdbcTemplate kết nối tới MySQL để ghi lại ngữ cảnh.
     */
    @Bean
    public ChatMemory chatMemory(JdbcTemplate jdbcTemplate) {
        return new JdbcChatMemory(jdbcTemplate);
    }
}
```

### Lớp REST Controller tích hợp ChatMemory

```java
package com.rhotels.controller;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.UUID;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient chatClient;

    public BookingController(ChatClient.Builder builder, ChatMemory chatMemory) {
        this.chatClient = builder
                .defaultSystem("Bạn là trợ lý ảo đặt phòng khách sạn R-Hotels.")
                // Gắn MessageChatMemoryAdvisor vào ChatClient, trỏ tới bean JdbcChatMemory
                .defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory))
                .build();
    }

    @GetMapping("/chat")
    public ChatResponseDto chat(
            @RequestParam String message, 
            @RequestParam(required = false) String conversationId) {
        
        // Logic phòng thủ thiết lập Session an toàn
        // Nếu client không gửi lên conversationId (Lần chat đầu tiên), hệ thống tự động sinh UUID mới
        String activeConversationId = (conversationId == null || conversationId.trim().isEmpty()) 
                ? UUID.randomUUID().toString() 
                : conversationId;

        // Gọi AI Agent kèm theo ID hội thoại để nạp lại trí nhớ
        String responseContent = this.chatClient.prompt()
                .user(message)
                // Gán mã hội thoại vào Advisor để nó biết cần trích xuất bản ghi nào từ Database
                .advisors(a -> a.param("chat_memory_conversation_id", activeConversationId))
                .call()
                .content();

        // Trả về cả câu trả lời của AI và mã Conversation ID để Client lưu lại cho lượt gọi kế tiếp
        return new ChatResponseDto(activeConversationId, responseContent);
    }

    // DTO Đóng gói dữ liệu trả về cho phía Front-end
    public record ChatResponseDto(String conversationId, String response) {}
}
```

## 3. Thuyết minh kiến trúc đồng bộ dữ liệu

Kiến trúc này giải quyết triệt để bài toán Scale-out (mở rộng theo chiều ngang) của hệ thống phân tán thông qua các cơ chế sau:

1. **State Externalization (Trích xuất trạng thái ra ngoài):** Trong kiến trúc Microservices / Kubernetes, các Pod (Instance ứng dụng) phải duy trì tính chất Phi trạng thái (Stateless). Bằng cách loại bỏ `InMemoryChatMemory`, chúng ta đã tước bỏ trạng thái lưu trữ trên RAM của ứng dụng và đẩy nó ra một dịch vụ lưu trữ bên ngoài (External Store) là Database MySQL. Nhờ vậy, Pod có thể bị tắt, khởi động lại, hay nhân bản lên hàng chục bản sao (Replicas) mà không ảnh hưởng tới dữ liệu lịch sử hội thoại.
2. **Đồng bộ hội thoại qua Shared Database:** Khi khách hàng gửi yêu cầu nhắn tin đầu tiên vào Pod A, Pod A sử dụng `JdbcChatMemory` ghi tin nhắn kèm `conversationId` xuống MySQL. Đến yêu cầu nhắn tin thứ hai, Load Balancer có thể điều hướng ngẫu nhiên sang Pod B. Lúc này Pod B tiếp nhận `conversationId` từ client, nó sẽ gọi `JdbcChatMemory` truy vấn vào chung Database MySQL đó. Toàn bộ chuỗi hội thoại cũ ngay lập tức được khôi phục vào ngữ cảnh (Context) trước khi gửi tới LLM. Khách hàng sẽ cảm nhận cuộc trò chuyện diễn ra hoàn toàn liền mạch, dù ở tầng vật lý yêu cầu của họ đang được luân chuyển giữa các máy chủ khác nhau.
3. **An toàn vòng đời dữ liệu (Data Persistence & Fault Tolerance):** Với cơ chế ghi dữ liệu vật lý xuống đĩa cứng của MySQL, lịch sử chat được đảm bảo an toàn tuyệt đối. Ngay cả khi toàn bộ cụm server gặp sự cố mất điện hàng loạt hoặc thực hiện quá trình triển khai mã nguồn mới (Zero-downtime deployment), lịch sử hỗ trợ khách hàng không bị xóa nhòa. Khách quay lại sau đó vẫn có thể trò chuyện tiếp tục.
