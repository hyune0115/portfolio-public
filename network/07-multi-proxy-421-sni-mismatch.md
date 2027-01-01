# 망연계 구간 421 Misdirected Request — 업스트림 SNI 누락 분석 및 해결

## 1. 배경

1) 클라이언트 → 인바운드 Nginx → 망연계 프록시 → 내부 백엔드 구성
2) 서비스 요청 시 TLS 인증서 검증은 성공하나 `421 Misdirected Request` 발생
3) 특정 클라이언트뿐 아니라 내부에서 보낸 요청까지 동일하게 발생

## 2. 원인분석 요약

1) SNI·Host·업스트림 상태 코드를 담은 커스텀 로그로 **Nginx → 망연계** 구간으로 범위 축소
2) `tcpdump`·Wireshark 분석으로 업스트림 Client Hello에 SNI가 없음을 확인
3) Nginx는 기본값(`proxy_ssl_server_name off`)에서 업스트림에 SNI를 보내지 않음 — 망연계 프록시의
   SNI·Host 정합성 검사가 421의 원인인 것으로 추정
![업스트림 SNI 전달 전후](images/07-multi-proxy-421-sni-mismatch.svg)

## 3. AS-IS / TO-BE 비교

| 항목 | AS-IS | TO-BE |
|---|---|---|
| 업스트림 TLS | SNI 미전송 | `proxy_ssl_server_name on`, `proxy_ssl_name $host` |
| 서비스 응답 | 421 Misdirected Request | 정상 응답 |


## 4. 성과

1) 로그 기반 구간 격리와 패킷 캡처로 SNI 누락을 확인하고 서비스 정상화
2) 원인 분석부터 조치까지 단독 수행

---

## 상세 문서

원인 진단 과정과 패킷 분석 상세는 비공개 리포지토리에 별도 보관 중입니다. 필요 시
요청해주시면 공유드리겠습니다.
