# Nginx 기본 서버 설정 유실로 인한 미등록 도메인 유입 차단

## 1. 배경

1) `server_name`을 고정해 둔 프록시에 등록하지 않은 도메인의 요청이 들어와 처리되는 것을 확인

## 2. 원인분석 요약

1) 프록시 서버 업데이트 과정에서 기본 서버 설정(`default.conf`)이 사라짐
2) `server_name`이 일치하지 않는 요청은 기본 서버(미지정 시 첫 번째 블록)가 처리

![기본 서버 설정 유무에 따른 미등록 SNI 처리](images/02-nginx-default-server-unregistered-sni.svg)

## 3. AS-IS / TO-BE 비교

| 항목 | AS-IS | TO-BE |
|---|---|---|
| 기본 서버 | 설정 유실 | `default_server` 재정의 |
| 미등록 SNI 요청 | 다른 서버 블록에서 수용 | `ssl_reject_handshake on`으로 핸드셰이크 거부 |

## 4. 성과

1) 미등록 도메인 요청을 TLS 핸드셰이크 단계에서 차단
2) 적용 후 미등록 도메인 요청이 거부되는 것을 확인
3) 원인 분석부터 조치까지 단독 수행
