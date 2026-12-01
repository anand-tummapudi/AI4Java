*Day 1: How an LLM actually works + Your first Java + LLM call*

You already know Java. Today you learn the 5 ideas that make all of AI make sense.

### 1. What to Explore Thoroughly (30 min)

*A. LLM = Next-word predictor, not a brain*
It reads your prompt and predicts the most likely next word, over and over. That's it. That's why it can be brilliant and also hallucinate confidently. Your job as a Java dev is to _constrain_ it with tools, data, and guardrails.

*B. The 5 terms you must know cold:*
- *Token:* ∼4 chars = 1 token. `Hello world` = 2 tokens. You pay per token. A 100-page PDF = ∼50,000 tokens.
- *Context Window:* How much it can remember at once. GPT-5 = 400k tokens, Claude = 200k. If you exceed it, it forgets the start.
- *System Prompt:* Hidden instructions you give first. Eg: `You are a banking assistant. Never reveal account numbers. Answer only from provided docs.`
- *Temperature:* 0 = deterministic, factual. 0.7-1.0 = creative, random. For enterprise, always use *0 to 0.2*.
- *Function Calling / Tools:* How LLM calls your Java method. It doesn't run code — it outputs JSON like `{"tool":"getOrderStatus","args":{"id":"123"}}` and YOUR Java code runs it.

*C. Why Java + AI is different from Python demos:*
Python demos call LLM directly. Production Java wraps it: Spring Boot -> Circuit Breaker -> Timeout -> Audit log -> Token budget. That's your 20 years advantage.

### 2. What to Write Today (60 min)

Create a new Spring Boot project. Don't use Spring AI yet today — first see the raw call, so you understand what Spring AI hides.

*Step 1: Create project*
Use http://start.spring.io: Java 21, Spring Boot 3.5, Dependencies: `Spring Web`

*Step 2: `pom.xml` — add this:*
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
</dependency>
*Step 3: Create `application.properties`:*
server.port=8080
openai.api.key=YOUR_KEY_HERE
# Get key from platform.openai.com / console.anthropic.com
# Use $20 free credit, set $5 spending limit
*Step 4: Create `LlmService.java` — your first LLM call:*
package com.ai.day1;

import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;
import java.util.*;

@Service
public class LlmService {

    private final RestClient restClient = RestClient.builder()
        .baseUrl("https://api.openai.com/v1")
        .defaultHeader("Authorization", "Bearer " + System.getenv("OPENAI_API_KEY"))
        .defaultHeader("Content-Type", "application/json")
        .build();

    public String ask(String userQuestion) {
        // This Map is the exact JSON sent to LLM
        Map<String, Object> body = Map.of(
            "model", "gpt-4o-mini", // cheap, fast, perfect for learning
            "temperature", 0.0,     // 0 = factual, for enterprise
            "max_tokens", 500,
            "messages", List.of(
                Map.of("role", "system", "content",
                    "You are a helpful Java assistant. Answer in 3 bullet points max. If you don't know, say I don't know."),
                Map.of("role", "user", "content", userQuestion)
            )
        );

        Map response = restClient.post()
            .uri("/chat/completions")
            .body(body)
            .retrieve()
            .body(Map.class);

        // Response path: choices[0].message.content
        List<Map> choices = (List<Map>) response.get("choices");
        Map message = (Map) choices.get(0).get("message");
        return (String) message.get("content");
    }
}
*Step 5: Create `ChatController.java`:*
package com.ai.day1;

import org.springframework.web.bind.annotation.*;

@RestController
public class ChatController {
    private final LlmService llmService;
    public ChatController(LlmService llmService) {
        this.llmService = llmService;
    }

    @PostMapping("/api/chat")
    public String chat(@RequestBody Map<String, String> req) {
        return llmService.ask(req.get("question"));
    }
}
### 3. How to Test It (15 min)

Run app, then in terminal:
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"Explain Spring Boot in 3 bullets"}'
Try these 3 experiments and note the difference:
1. Ask same question twice — with temperature 0, answer should be almost same
2. Change temperature to 1.0 in code, restart — answers become random/creative
3. Change system prompt to `You are a pirate` — see how system prompt controls everything

*Success =* You get a real answer from OpenAI through YOUR Java code. Save this project as `java-ai-day1` on GitHub.

### 4. Interview Question For Today

*Q: "What is temperature and what value would you use in a banking app?"*

*Your answer (say this in interview):*
> Temperature controls randomness. 0 is deterministic, 1 is creative. In banking, I use 0 to 0.2 because we need same answer for same input, auditability, and no hallucination. I would use higher temperature only for marketing copy generation, never for financial calculations.

---
*Tomorrow (Day 2):* We replace this raw RestClient code with *Spring AI ChatClient* + Chat Memory — your code becomes 5 lines.

Did you get the API key set up? If you get stuck on the key, tell me and I'll show you the free alternative with Gemini.