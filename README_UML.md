# 오늘득템 프로젝트 UML 다이어그램

이 프로젝트의 UML 다이어그램을 시각화하기 위한 PlantUML 파일들입니다.

## 파일 목록

1. **uml-diagrams.puml** - 클래스 다이어그램 (아키텍처 레이어 구조)
2. **uml-sequence-diagrams.puml** - 시퀀스 다이어그램 (주요 기능 흐름)
3. **uml-component-diagram.puml** - 컴포넌트 다이어그램 (시스템 구성)
4. **uml-erd-diagram.puml** - ERD 다이어그램 (데이터베이스 관계)

## 사용 방법

### 1. 온라인에서 보기 (가장 쉬운 방법)

1. **PlantUML 온라인 에디터** 접속: https://www.plantuml.com/plantuml/uml/
2. 각 `.puml` 파일의 내용을 복사해서 붙여넣기
3. 자동으로 다이어그램이 생성됩니다

### 2. VS Code에서 보기

1. VS Code 확장 프로그램 설치:
   - "PlantUML" 확장 프로그램 설치
2. `.puml` 파일 열기
3. `Alt + D` 또는 우클릭 → "Preview PlantUML"

### 3. IntelliJ IDEA에서 보기

1. PlantUML 플러그인 설치
2. `.puml` 파일 열기
3. 다이어그램이 자동으로 표시됩니다

### 4. 이미지로 내보내기

온라인 에디터에서:
- 우측 상단의 "Export" 버튼 클릭
- PNG, SVG, PDF 등으로 다운로드 가능

## 다이어그램 설명

### 1. 클래스 다이어그램 (uml-diagrams.puml)
- 전체 아키텍처 레이어 구조
- Controller → Service → Repository → Entity 관계
- 엔티티 간 관계

### 2. 시퀀스 다이어그램 (uml-sequence-diagrams.puml)
- 회원가입 흐름
- 게시글 작성 흐름
- 채팅 메시지 전송 흐름
- 게시글 검색 흐름

### 3. 컴포넌트 다이어그램 (uml-component-diagram.puml)
- 시스템 전체 구성 요소
- 외부 서비스와의 연결
- 데이터 흐름

### 4. ERD 다이어그램 (uml-erd-diagram.puml)
- 데이터베이스 테이블 구조
- 테이블 간 관계 (1:N, N:M)
- 주요 컬럼 정보

## 포트폴리오 활용 팁

1. **노션에 삽입**: 이미지로 내보낸 후 노션에 삽입
2. **GitHub README**: 마크다운으로 이미지 링크 추가
3. **PDF 포트폴리오**: PDF로 내보내서 첨부

## 추가 정보

- PlantUML 공식 사이트: https://plantuml.com/
- 문법 가이드: https://plantuml.com/guide

