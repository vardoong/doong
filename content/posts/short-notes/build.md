---
date: '2026-11-26T10:37:15+09:00'
draft: false
title: "짧은 노트 - 빌드 (java/spring)"
---

# build.gradle

## plugins

### `id 'java'`와 `id 'java-library'` 차이

- `id 'java-library'`는 `java` 플러그인에 **라이브러리용 기능**이 더해진 플러그인
- `api`라는 의존성 설정이 추가됨
  - `implementation`: 이 모듈 안에서만 쓰는 의존성, 모듈을 갖다 쓰는 쪽에는 노출하지 않음
  - `api`: 이 모듈의 공개 API에 포함되는 의존성, 갖다 쓰는 쪽에도 노출함
- `java-library` 내부에서 `java`를 적용함
  - 루트에서 `pluginManager.withPlugin('java')` 콜백도 그대로 실행됨
