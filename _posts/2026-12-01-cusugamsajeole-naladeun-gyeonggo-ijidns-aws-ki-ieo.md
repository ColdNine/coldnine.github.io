---
layout: single
title: 추수감사절에 날아든 경고... 이지DNS, AWS 키 이어 고객 정보·메일 비밀번호 해시 노출
date: 2026-12-01 12:20:00 +0900
categories: [boannews, incident]
tags: [이지, 고객, 비밀번호, 노출, 결제, 관리, 메일]
source_url: https://www.boannews.com/news/articleView.html?idxno=147664
auto_generated: true
---

## Keywords
이지, 고객, 비밀번호, 노출, 결제, 관리, 메일

## Summary
도메인·DNS 관리 업체 이지DNS(easyDNS)가 해커의 침입으로 고객이 맡겨 둔 아마존웹서비스(AWS) 키와 연락처, 메일 서비스 비밀번호 해시 등이 노출됐다고 밝혔다. Jeftovic) 이지DNS 최고경영자가 11월 27일(현지시각) 회사 블로그에 올린 공지에 따르면, 회사는 26일 오전 자사 AWS 계정에 무단 로그인이 있었다는 사실을 알아챘다. 이지DNS는 아마존의 DNS 서비스 루트53(Route 53) 연동 기능을 제공하는데, 이 기능을 쓰는 고객은 자기 AWS 키를 이지DNS 관리 화면에 저장해 둔다. 30일 오전 추가 공지에 따르면 이지메일 비밀번호는 일요일부터 고유 솔트를 붙인 SHA512-CRYPT 방식으로 5만 번 반복 처리해 저장하고 있다.

---
*This post was automatically generated from [보안뉴스 사건·사고 section](https://www.boannews.com/news/articleList.html?sc_section_code=S1N2&view_type=sm). [Read original article →](https://www.boannews.com/news/articleView.html?idxno=147664)*
