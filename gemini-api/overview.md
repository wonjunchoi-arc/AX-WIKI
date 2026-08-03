---
type: Overview
title: Gemini API 개요
description: Google Cloud Gemini Enterprise Agent Platform·Vertex AI Gemini API를 프로덕션에서 운영할 때 필요한 용량 계획·비용 산정 지식 모음.
tags:
- overview
- gemini-api
- vertex-ai
timestamp: '2026-07-29T00:00:00+09:00'
---

# 개요

`gemini-api/`는 Gemini API 자체의 프롬프트 작성법이 아니라, **Gemini API를 프로덕션 워크로드에 붙일 때 필요한 운영·용량·비용 지식**을 다룬다. 첫 주제는 Provisioned Throughput(GSU) 용량 산정이다 — Pay-as-you-go 공용 용량 대신 특정 모델의 처리량을 예약하는 상품을 얼마나 사야 하는지 계산하는 방법.

핵심 관점은 **응답시간(latency)과 GSU 소비량은 별개**라는 것이다. GSU는 "요청당 조정(가중) 토큰 × 초당 요청 시작 수"로 결정되며, 개별 요청이 몇 초 걸렸는지는 공식에 직접 들어가지 않는다. 이 구분을 놓치면 필요한 처리량을 과소·과대평가하기 쉽다.

# 페이지 목록

* [Gemini Provisioned Throughput과 GSU 산정](provisioned-throughput-and-gsu.md) - GSU 개념, 조정 토큰(소진율) 계산, QPS와 응답시간의 관계, 롤링 윈도우, 초과 트래픽 처리(dedicated/spillover/shared), 가격, 모니터링, 구매 전 권장 산정 절차.
* [OCR·매핑 파이프라인 GSU 산정 사례](ocr-mapping-pipeline-gsu-case-study.md) - 위 개념을 실제 파이프라인(Gemini 3.1 Pro OCR 2단계 + Gemini 3.5 Flash 매핑)에 적용해 문서 유입 속도별 필요 GSU를 산정한 실전 사례.

# 원본 자료

* [/raw/gemini-api/provisioned-throughput-gsu-guide-2026-07.md](/raw/gemini-api/provisioned-throughput-gsu-guide-2026-07.md) - 2026-07-28 기준 Gemini Provisioned Throughput·GSU 가이드 원문.
