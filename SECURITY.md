# 보안 설계서 (Security Architecture) · 콘크리트기사 CBT 80제

- **HTTP 보안 응답 헤더 (`vercel.json`)**: `Content-Security-Policy` (`frame-ancestors 'none'`, `object-src 'none'`), `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy`, `Cross-Origin-Opener-Policy: same-origin`
- **CDN 공급망 무결성 (SRI)**: KaTeX 0.16.11 및 ONNX Runtime Web 1.21.0에 SHA-384 해시 고정
- **DOM XSS 방어 (`app.js`)**: `DOMParser` 기반 화이트리스트 새니타이저(`sanitizeHtml`)
- **로컬 서버 방어 (`server.py`)**: `127.0.0.1` 루프백 바인딩, 점파일·소스파일 `403` 차단
