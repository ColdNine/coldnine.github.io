---
layout: single
title: SOOP, 해킹으로 개인정보 유출... SQL인젝션에 당했다
date: 2026-12-09 15:26:00 +0900
categories: [boannews, incident]
tags: [공격, 유출, 접근, 데이터베이스, 사용, 토큰, 개인정보]
source_url: https://www.boannews.com/news/articleView.html?idxno=147887
auto_generated: true
---

## Keywords
공격, 유출, 접근, 데이터베이스, 사용, 토큰, 개인정보

## Summary
숲은 공지사항을 통해 “이달 6일 허가받지 않은 외부 공격자가 당사 시스템에 비정상적으로 접근해 일부 회원의 개인정보를 유출한 사실을 확인했다”고 밝혔다. 유출 경위를 보면 공격자는 6일 숲 공식 커머스 서비스 ‘숲토어’ 제휴 관리 기능의 보안 취약점(SQL 인젝션)을 악용해 데이터베이스에 비정상적으로 접근, 일부 회원의 개인정보를 외부로 유출했다. 숲이 사고 당시의 웹 접속 기록을 바탕으로 공격 요청을 재현해 확인한 결과에 따르면 유출 항목은 △ID △포인트 및 활동 기록 △숲토어 회원정보 △숲토어 주문정보 △글로벌 계정 이전 기록 △회원이 허용한 범위에서 제휴 앱이 SOOP 오픈 API를 이용할 때 사용하는 접근·갱신 토큰 △숲과 외부 서비스 간 계정 연동에 사용하는 접근·갱신 토큰 △글로벌 숲 계정 데이터 이전 시 사용한 접근·갱신 토큰 관련 값 등이다. 이에 SQL인젝션 공격에 당했다는 것은 웹·애플리케이션 단에서 외부 입력값을 걸러내는 기초적인 보안 조치가 미흡했다는 지적이 나온다.

---
*This post was automatically generated from [보안뉴스 사건·사고 section](https://www.boannews.com/news/articleList.html?sc_section_code=S1N2&view_type=sm). [Read original article →](https://www.boannews.com/news/articleView.html?idxno=147887)*
