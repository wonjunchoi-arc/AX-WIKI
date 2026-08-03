---
type: Overview
title: 오픈소스 LLM 제작 레시피
description: LLM을 처음부터 만드는 전체 과정(사전학습→SFT→DPO/RL)을 공부하기 위한 오픈소스 레퍼런스 모델·자료 비교 모음.
tags:
- overview
- llm-training
- open-source
timestamp: '2026-07-27T00:00:00+09:00'
---

# 개요

`llm-training/`은 LLM을 API로 소비하는 방법이 아니라, **LLM 자체를 처음부터 어떻게 만드는지**(데이터 정제 → 사전학습 → mid-training → SFT → DPO/RL) 공부하기 위한 오픈소스 레퍼런스 모델과 자료를 다룬다. [`ai-practice/`](/ai-practice/overview.md)가 "AI 에이전트를 지휘해 문제를 푸는 방법론"을 다루는 것과 달리, 이 섹션은 "LLM이라는 결과물 자체가 어떤 절차로 만들어지는가"라는 별개 도메인을 축적 대상으로 삼는다.

핵심 관점은 커뮤니티가 두 가지 평가축을 구분한다는 것이다: **훈련 과정을 공부하기 좋은 모델**(데이터·코드·체크포인트·로그를 얼마나 투명하게 공개했는가)과 **실제로 실행했을 때 가장 성능 좋은 모델**은 다르다. 이 섹션은 전자, 즉 "제작 과정 교과서"로서의 가치를 기준으로 모델을 비교한다.

# 페이지 목록

* [오픈소스 LLM 제작 레시피 비교 (2026-07)](oss-llm-recipe-comparison.md) - Olmo 3, SmolLM3, Apertus, LLM360 K2/K2-V2, YuLan-Mini, EuroLLM-22B, KORMo를 "제작 과정 공개 범위"와 "커뮤니티 검증 규모" 두 축으로 비교한 순위표.
