---

## GPT 요청 형식 및 예제

GPT에 요청을 보낼 때, 단순히 메시지 문자열만을 입력해서는 안 됨.

### DTO 클래스 형식

GPT 요청을 위한 DTO 클래스 :

```java
@Getter
@Setter
public class GPTRequestDTO {

    private String model;
    private List<Message> messages;

    @Getter
    @Setter
    public static class Message {
        private String role;
        private String content;
    }
}
```



### 프론트엔드 요청 예시

프론트엔드에서 요청을 보낼 때는 JSON 형식으로 다음과 같은 구조를 사용해야 함:

```json
{
  "messages": [
    {
      "role": "user",
      "content": "저녁메뉴 10가지 추천"
    }
  ]
}
```

여기서 `"role"`은 메시지를 보낸 사람의 역할을 나타내며, `"content"`는 사용자가 요청한 내용.

### GPT의 응답 예시

GPT의 응답은 다음과 같은 구조로 반환:

```json
{
    "choices": [
        {
            "message": {
                "role": "assistant",
                "content": "- **삼겹살 BBQ**\n- **짜장면**\n- **부대찌개**\n- **오삼불고기**\n- **해물 순두부찌개**\n- **소고기 국수**\n- **떡볶이**\n- **잡채밥**\n- **치킨마요덮밥**\n- **해물 파스타**"
            }
        }
    ]
}
```

### 요청 보내기

```
       Mono<GPTResponseDTO> responseMono = webClient.post()
                .uri(apiUrl)
                .header(HttpHeaders.AUTHORIZATION, "Bearer " + apiKey)
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(request)
                .retrieve()
                .bodyToMono(GPTResponseDTO.class);

```
WebClient 를 이용하여 요청을 보낼시 수월하게 응답 받을 수 있음.

응답의 `"content"` 필드에는 요청에 대한 GPT의 답변이 포함 되며 이를 활용해서 코드를 짜면 됨.

