# MCP Spring Boot Application (`mcp-app`)

Dự án này là một ứng dụng Spring Boot tích hợp trí tuệ nhân tạo (AI) thông qua **Spring AI** và sử dụng **Model Context Protocol (MCP)** để mở rộng khả năng của mô hình ngôn ngữ lớn (LLM - cụ thể ở đây là OpenAI) bằng các công cụ bên ngoài (Tools).

---

## 📋 Mục lục
1. [Giới thiệu dự án](#giới-thiệu-dự-án)
2. [Đi sâu vào Model Context Protocol (MCP)](#đi-sâu-vào-model-context-protocol-mcp)
   - [MCP là gì?](#mcp-là-gì)
   - [Tại sao nên dùng MCP?](#tại-sao-nên-dùng-mcp)
   - [Nếu KHÔNG dùng MCP thì sao?](#nếu-không-dùng-mcp-thì-sao)
   - [MCP được dùng cho những gì?](#mcp-được-dùng-cho-những-gì)
3. [Cấu trúc thư mục dự án](#cấu-trúc-thư-mục-dự-án)
4. [Hướng dẫn cài đặt & khởi chạy](#hướng-dẫn-cài-đặt--khởi-chạy)
5. [Kiểm thử API](#kiểm-thử-api)

---

## 🚀 Giới thiệu dự án

Ứng dụng cung cấp một API Endpoint đơn giản `/ai/chat` cho phép gửi câu hỏi dạng prompt đến OpenAI. Điểm đặc biệt của dự án này là việc tích hợp **Spring AI MCP Client Starter** (`spring-ai-starter-mcp-client`). 

Khi khởi chạy, ứng dụng sẽ đọc cấu hình từ file [servers.json](file:///d:/mcp-app/src/main/resources/servers.json), tự động kết nối với các **MCP Servers** được cấu hình sẵn (trong dự án này là `@modelcontextprotocol/server-filesystem` thông qua giao thức STDIO), từ đó tự động cung cấp cho LLM các công cụ tương tác trực tiếp với hệ thống tệp tin (filesystem) trên máy của bạn.

---

## 🔍 Đi sâu vào Model Context Protocol (MCP)

### MCP là gì?
**Model Context Protocol (MCP)** là một giao thức mở (open-standard protocol) được thiết kế và công bố bởi Anthropic. Nó thiết lập một cách thức giao tiếp chuẩn hóa, an toàn và nhất quán giữa:
* **MCP Clients**: Các ứng dụng AI (như Claude Desktop, hoặc ứng dụng Spring Boot này của chúng ta).
* **MCP Servers**: Các dịch vụ độc lập cung cấp dữ liệu, tài nguyên (resources), lời nhắc mẫu (prompts) hoặc các công cụ thực thi (tools).

MCP hoạt động tương tự như cách **Language Server Protocol (LSP)** chuẩn hóa sự giao tiếp giữa các trình soạn thảo mã nguồn (VS Code, IntelliJ) với các bộ phân tích ngôn ngữ lập trình (linters, autocomplete engines).

```mermaid
graph LR
    subgraph Client Application
        App[mcp-app / Spring Boot] <--> Client[Spring AI MCP Client]
    end
    
    subgraph LLM
        OpenAI[OpenAI API / GPT-4o]
    end
    
    subgraph MCP Servers
        FS[Filesystem Server]
        DB[Database Server]
        Slack[Slack/API Server]
    end
    
    App <--> OpenAI
    Client <-->|Giao thức STDIO / HTTP| FS
    Client <-->|Giao thức STDIO / HTTP| DB
    Client <-->|Giao thức STDIO / HTTP| Slack
```

---

### Tại sao nên dùng MCP?

1. **Chuẩn hóa (Standardization):**
   Thay vì mỗi nhà phát triển phải tự viết code tích hợp API tùy chỉnh cho mỗi LLM hoặc mỗi framework khác nhau (LangChain, Spring AI, LlamaIndex...), MCP định nghĩa một chuẩn giao tiếp chung duy nhất. Bất kỳ MCP Client nào cũng có thể nói chuyện trực tiếp với bất kỳ MCP Server nào.
2. **Tách biệt logic (Decoupling):**
   Logic nghiệp vụ xử lý dữ liệu hoặc thực thi API bên ngoài được chuyển hoàn toàn sang MCP Server. Ứng dụng chính của bạn (`mcp-app`) chỉ cần đóng vai trò Client kết nối, giúp kiến trúc ứng dụng cực kỳ tinh gọn và dễ nâng cấp độc lập.
3. **Tự động khám phá công cụ (Dynamic Tool Discovery):**
   Khi MCP Client kết nối đến Server, nó sẽ truy vấn danh sách công cụ mà Server cung cấp. Client (Spring AI) sẽ tự động chuyển đổi các định nghĩa này thành cấu hình function-calling cho LLM mà không yêu cầu bạn phải viết code khai báo `@Tool` thủ công cho từng chức năng.
4. **Bảo mật và Phân quyền (Security & Sandboxing):**
   Mô hình AI không trực tiếp chạy code hệ thống. Nó chỉ gửi yêu cầu thực thi công cụ tới MCP Server. MCP Server hoạt động như một lớp bảo vệ (gateway) giới hạn quyền truy cập (ví dụ: chỉ cho phép thao tác trong các thư mục được chỉ định trước).

---

### Nếu KHÔNG dùng MCP thì sao?

* **Phân mảnh và code cồng kềnh (Monolithic & Spaghetti Code):**
  Bạn sẽ phải viết mã nguồn Java để kết nối trực tiếp đến các thư mục tệp tin, viết code gọi JDBC đến cơ sở dữ liệu, hoặc cài đặt SDK của Jira, GitHub, Slack... trực tiếp bên trong ứng dụng Spring Boot của bạn.
* **Độ linh hoạt cực kỳ kém:**
  Nếu bạn muốn đổi từ việc gọi OpenAI sang Claude (Anthropic) hoặc sử dụng một framework AI khác, bạn sẽ phải viết lại toàn bộ lớp chuyển đổi công cụ (tool wrappers).
* **Khó tái sử dụng:**
  Các công cụ bạn viết riêng cho ứng dụng Java Spring Boot sẽ không thể chia sẻ hoặc tái sử dụng cho một ứng dụng AI khác được viết bằng Python, Node.js hay các công cụ client như Claude Desktop. Với MCP, một MCP Server viết bằng Node.js có thể được dùng chung bởi cả client Java, Python, Go hay Desktop App.

---

### MCP được dùng cho những gì?

MCP được thiết kế xung quanh 3 thực thể cốt lõi mà mô hình ngôn ngữ cần:
1. **Resources (Tài nguyên):**
   Cung cấp dữ liệu dạng đọc (read-only) vào ngữ cảnh của LLM. Ví dụ: tài liệu API, log hệ thống, mã nguồn dự án, dữ liệu từ cơ sở dữ liệu.
2. **Prompts (Lời nhắc mẫu):**
   Cung cấp các mẫu prompt có sẵn (templates) giúp người dùng thực hiện nhanh các tác vụ cụ thể (như phân tích log, review code...).
3. **Tools (Công cụ):**
   Cho phép mô hình AI **thực hiện hành động** (write/execute). Đây là phần được ứng dụng nhiều nhất:
   * **Thao tác tệp tin:** Đọc, viết, tìm kiếm, liệt kê thư mục (đang cấu hình trong dự án).
   * **Truy vấn Database:** Đọc/ghi dữ liệu Postgres, MySQL, MongoDB.
   * **Giao tiếp ngoại vi:** Gửi tin nhắn Slack, tạo Issue trên GitHub, gửi Email qua Gmail, tìm kiếm Web qua Brave Search/Google.
   * **Thực thi mã nguồn:** Chạy code trong môi trường sandbox (Docker) để giải quyết các bài toán toán học hoặc phân tích dữ liệu phức tạp.

---

## 📁 Cấu trúc thư mục dự án

Dưới đây là các file quan trọng trong dự án thể hiện cách thức MCP được cài đặt:

* [pom.xml](file:///d:/mcp-app/pom.xml): Chứa các dependencies của Spring AI và đặc biệt là `spring-ai-starter-mcp-client` để kích hoạt các tính năng client kết nối MCP Server.
* [application.properties](file:///d:/mcp-app/src/main/resources/application.properties): Cấu hình cổng chạy ứng dụng (`8081`), khai báo API Key của OpenAI và đường dẫn đến cấu hình các MCP Servers (`classpath:servers.json`).
* [servers.json](file:///d:/mcp-app/src/main/resources/servers.json): Định nghĩa danh sách các MCP Server cần chạy. Ở đây đang khai báo server `filesystem` được tải và chạy trực tiếp qua `npx`.
* [AiController.java](file:///d:/mcp-app/src/main/java/com/mcp/app/controller/AiController.java): Định nghĩa API REST. Tự động nhận `ToolCallbackProvider` được Spring AI sinh ra từ các MCP Servers đã đăng ký và nạp vào `ChatClient`.

---

## 🛠️ Hướng dẫn cài đặt & khởi chạy

### 1. Chuẩn bị môi trường
* **Java 21** trở lên.
* **Node.js & npm** (để chạy MCP Filesystem server qua `npx`).
* Có tài khoản OpenAI và đã tạo API Key.

### 2. Cấu hình MCP Server
Mở file [servers.json](file:///d:/mcp-app/src/main/resources/servers.json) và chỉnh sửa đường dẫn thư mục mà bạn muốn cho phép AI truy cập:
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "D:/your-allowed-directory-1",
        "D:/your-allowed-directory-2"
      ]
    }
  }
}
```
> ⚠️ **Lưu ý:** Đảm bảo các thư mục bạn khai báo ở `args` thực sự tồn tại trên máy tính của bạn.

### 3. Thiết lập biến môi trường
Thiết lập API Key cho OpenAI trong terminal của bạn trước khi chạy dự án:

* **Windows (Command Prompt):**
  ```cmd
  set OPEN_AI_KEY=your_openai_api_key_here
  ```
* **Windows (PowerShell):**
  ```powershell
  $env:OPEN_AI_KEY="your_openai_api_key_here"
  ```
* **Linux / macOS:**
  ```bash
  export OPEN_AI_KEY="your_openai_api_key_here"
  ```

### 4. Khởi chạy ứng dụng
Chạy lệnh Maven dưới thư mục gốc của dự án:
```bash
./mvnw spring-boot:run
```
Ứng dụng sẽ khởi chạy trên cổng `8081`.

---

## 🧪 Kiểm thử API

Bạn có thể gửi một yêu cầu `POST` tới endpoint `/ai/chat` kèm theo câu hỏi (query) yêu cầu AI tương tác với hệ thống tệp tin trong thư mục được cấp quyền.

**Ví dụ yêu cầu AI tạo file mới:**
```bash
curl -X POST http://localhost:8081/ai/chat \
     -d "query=Hãy tạo một file tên là hello.txt trong thư mục được cấu hình và ghi vào đó nội dung 'Xin chào từ Spring Boot MCP Client!'"
```

**Ví dụ yêu cầu AI đọc và phân tích file:**
```bash
curl -X POST http://localhost:8081/ai/chat \
     -d "query=Liệt kê các tệp tin trong thư mục của tôi và cho biết file hello.txt có nội dung gì?"
```

Nhờ vào giao thức MCP, AI sẽ tự động phân tích câu lệnh, nhận diện công cụ ghi/đọc file được cung cấp bởi `server-filesystem`, thực thi thông qua MCP client và trả về kết quả cuối cùng cho bạn một cách thông minh!
