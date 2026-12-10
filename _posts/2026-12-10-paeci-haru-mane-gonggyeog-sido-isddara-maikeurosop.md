---
layout: single
title: 패치 하루 만에 공격 시도 잇따라... 마이크로소프트 ASP.NET 결함 ‘NemesIIS’ 노려
date: 2026-12-10 15:30:00 +0900
categories: [boannews, incident]
tags: [공격, 서버, 코드, 실행, 결함, 시도, 프레]
source_url: https://www.boannews.com/news/articleView.html?idxno=147902
auto_generated: true
---

## Keywords
공격, 서버, 코드, 실행, 결함, 시도, 프레

## Summary
공격자는 로그인하지 않아도, 사용자가 아무것도 누르지 않아도 IIS 애플리케이션 권한으로 서버에서 원하는 코드를 돌릴 수 있다. 이들이 공개한 시연 영상엔 익스체인지 웹메일, 원격 데스크톱 웹 접속, 윈도 업데이트 서버(WSUS) 등 IIS 기반 서비스 5곳에서 코드가 실행되는 것으로 보이는 장면이 담겼다. 서치라이트사이버는 공격 코드가 공개되고 위협 분석 기업 그레이노이즈(GreyNoise)가 실제 공격 활동을 보고한 뒤 기술 분석 전문을 내놨다. IIS 접속 로그와 리버스 프록시 로그, 웹 방화벽 로그에서 ‘nemesiis-cve-2026-142748-poc’ 같은 사용자 에이전트 문자열이나 ‘NEMESIIS’ 같은 응답 표식을 찾아보고, IIS 작업 프로세스(w3wp.exe)가 낯선 프로그램을 띄웠는지도 살피라고 했다.

---
*This post was automatically generated from [보안뉴스 사건·사고 section](https://www.boannews.com/news/articleList.html?sc_section_code=S1N2&view_type=sm). [Read original article →](https://www.boannews.com/news/articleView.html?idxno=147902)*
