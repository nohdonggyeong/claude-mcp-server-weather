## Weather MCP Server

National Weather Service(NWS) API를 사용해 미국 주별 경보와 좌표 기반 예보를 제공하는 MCP 서버입니다.

### 기능
- `get_alerts(state)`: 미국 주(2글자 코드) 경보 조회
- `get_forecast(latitude, longitude)`: 위도/경도 기반 예보 조회

### 실행 방법 (로컬)
```bash
cd /Users/donggyeong/study/claude-mcp/weather
uv run weather.py
```

### Claude 설정 방법
`claude_desktop_config.json`에 MCP 서버를 추가합니다.
```json
{
  "mcpServers": {
    "weather": {
      "command": "/Users/donggyeong/.local/bin/uv",
      "args": [
        "--directory",
        "/Users/donggyeong/study/claude-mcp/weather",
        "run",
        "weather.py"
      ]
    }
  }
}
```

### 질문 방법 (예시)
- "캘리포니아 주 경보 알려줘" → `get_alerts("CA")`
- "뉴욕 주 경보 알려줘" → `get_alerts("NY")`
- "샌프란시스코 예보 알려줘 (위도 37.7749, 경도 -122.4194)"
- "위도 40.7128, 경도 -74.0060 예보 보여줘"

### 참고
- NWS API: https://api.weather.gov
- MCP 서버 개발 참고: https://modelcontextprotocol.io/docs/develop/build-server
